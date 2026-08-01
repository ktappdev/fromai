<script lang="ts">
	import { pb } from '$lib/pocketbase.js';
	import { onMount } from 'svelte';

	let apiKey = $state('');
	let loading = $state(true);
	let copied = $state(false);
	let regenerating = $state(false);

	let telegramStatus = $state<{ connected: boolean; chat_id: string } | null>(null);
	let telegramCode = $state('');
	let telegramLoading = $state(false);
	let telegramError = $state('');
	let telegramSuccess = $state('');
	let skillCopied = $state(false);

	// Skill level
	const SKILL_LEVELS = [
		{ value: 'beginner', icon: '🟢', label: 'Beginner', description: 'New to programming — guided, smaller tasks' },
		{ value: 'intermediate', icon: '🟡', label: 'Intermediate', description: 'Comfortable with basics — standard difficulty' },
		{ value: 'advanced', icon: '🔴', label: 'Advanced', description: 'Experienced — complex problems, minimal guidance' },
	];
	let skillLevel = $state('');
	let initialSkillLevel = $state('');
	let skillSaving = $state(false);
	let skillSaved = $state(false);
	let skillError = $state('');

	async function loadSkillLevel() {
		try {
			const stats = await pb.getMyStats();
			if (stats?.skill_level) {
				skillLevel = stats.skill_level;
				initialSkillLevel = stats.skill_level;
			}
		} catch (e) {
			console.error('Failed to load skill level', e);
		}
	}

	const skillChanged = $derived(skillLevel !== '' && skillLevel !== initialSkillLevel);

	async function saveSkillLevel() {
		skillSaving = true;
		skillError = '';
		skillSaved = false;
		try {
			await pb.setSkillLevel(skillLevel);
			initialSkillLevel = skillLevel;
			skillSaved = true;
			setTimeout(() => (skillSaved = false), 2000);
		} catch (e: any) {
			skillError = e.message || 'Failed to save skill level';
		} finally {
			skillSaving = false;
		}
	}

	async function loadKey() {
		try {
			const key = await pb.getAPIKey();
			if (key) {
				apiKey = key;
			}
		} catch (e) {
			console.error('Failed to load API key', e);
		} finally {
			loading = false;
		}
	}

	async function regenerate() {
		regenerating = true;
		try {
			const key = await pb.regenerateAPIKey();
			if (key) {
				apiKey = key;
			}
		} catch (e) {
			console.error('Failed to regenerate API key', e);
		} finally {
			regenerating = false;
		}
	}

	async function copyKey() {
		await navigator.clipboard.writeText(apiKey);
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	async function loadTelegramStatus() {
		try {
			const status = await pb.getTelegramStatus();
			telegramStatus = status;
		} catch (e) {
			console.error('Failed to load Telegram status', e);
		}
	}

	async function verifyTelegram() {
		if (!telegramCode.trim()) return;
		telegramLoading = true;
		telegramError = '';
		telegramSuccess = '';
		try {
			const result = await pb.verifyTelegramCode(telegramCode.trim());
			telegramStatus = result;
			telegramCode = '';
			telegramSuccess = 'Telegram connected successfully!';
			setTimeout(() => (telegramSuccess = ''), 3000);
		} catch (e: any) {
			telegramError = e.message || 'Verification failed';
		} finally {
			telegramLoading = false;
		}
	}

	async function unsubscribeTelegram() {
		telegramLoading = true;
		telegramError = '';
		telegramSuccess = '';
		try {
			await pb.unsubscribeTelegram();
			telegramStatus = { connected: false, chat_id: '' };
			telegramSuccess = 'Unsubscribed from Telegram notifications';
			setTimeout(() => (telegramSuccess = ''), 3000);
		} catch (e) {
			telegramError = 'Failed to unsubscribe';
		} finally {
			telegramLoading = false;
		}
	}

	async function downloadSkill() {
		try {
			const res = await fetch('https://raw.githubusercontent.com/ktappdev/fromai/main/skills/fromai/SKILL.md');
			const blob = await res.blob();
			const url = URL.createObjectURL(blob);
			const a = document.createElement('a');
			a.href = url;
			a.download = 'SKILL.md';
			a.click();
			URL.revokeObjectURL(url);
		} catch (e) {
			console.error('Download failed', e);
		}
	}

	onMount(() => {
		// Skip load if no token (truly unauthenticated)
		if (!pb.getAuthToken()) {
			loading = false;
			return;
		}
		loadKey();
		loadTelegramStatus();
		loadSkillLevel();
	});
</script>

<div class="settings">
	<h2>Settings</h2>

	<!-- Skill Level — hero -->
	<div class="section section-skill">
		<h3>Skill Level</h3>
		<p class="desc">
			Tell AI agents your experience level so they can scope tasks appropriately.
		</p>

		<div class="skill-options">
			{#each SKILL_LEVELS as level}
				<label class="skill-option" class:selected={skillLevel === level.value}>
					<input
						type="radio"
						name="skill-level"
						value={level.value}
						bind:group={skillLevel}
						disabled={skillSaving}
					/>
					<span class="skill-icon">{level.icon}</span>
					<span class="skill-text">
						<span class="skill-label">{level.label}</span>
						<span class="skill-desc">{level.description}</span>
					</span>
				</label>
			{/each}
		</div>

		<div class="skill-save-row">
			<button onclick={saveSkillLevel} disabled={!skillChanged || skillSaving} class="btn-sm primary">
				{skillSaving ? 'Saving...' : 'Save'}
			</button>
			{#if skillError}
				<span class="error">{skillError}</span>
			{:else if skillSaved}
				<span class="success">✓ Saved</span>
			{/if}
		</div>

		<p class="cross-link">Set your level above, then <a href="#skill-download">download the AI Agent Skill file →</a></p>
	</div>

	<!-- AI Agent Skill + CLI API Key — 2-col grid -->
	<div class="agent-grid">
		<div class="section section-skill-download" id="skill-download">
			<h3>AI Agent Skill</h3>
			<p class="desc">
				<span class="required">REQUIRED</span> — Download the fromai skill file for your AI agent. This is required. Without it, the AI agent won't know how to scope tasks or determine difficulty. Place it where your agent looks for skills:
				<code>Claude Code</code> → <code>.claude/skills/</code> · <code>Cursor</code> → <code>.cursor/rules/</code> · <code>Copilot</code> → <code>.github/copilot-instructions.md</code>
			</p>
			<div class="skill-download">
				<button onclick={downloadSkill} class="btn-sm primary download-btn">⬇ Download SKILL.md</button>
				<span class="or-divider">or</span>
				<code class="skill-cmd">curl -O https://raw.githubusercontent.com/ktappdev/fromai/main/skills/fromai/SKILL.md</code>
				<button
					onclick={() => {
						navigator.clipboard.writeText('curl -O https://raw.githubusercontent.com/ktappdev/fromai/main/skills/fromai/SKILL.md');
						skillCopied = true;
						setTimeout(() => (skillCopied = false), 2000);
					}}
					class="btn-sm copy-btn"
				>
					{skillCopied ? '✓ Copied' : 'Copy'}
				</button>
			</div>
		</div>

		<div class="section">
			<h3>CLI API Key</h3>
			<p class="desc">
				Use this key with the fromai CLI to authenticate from the terminal.
				Run <code>fai init --key &lt;key&gt;</code> to set it up.
			</p>
			<p class="cross-link cli">Need to install the CLI first? <a href="/install">Install CLI →</a></p>

			{#if loading}
				<p class="muted">Loading...</p>
			{:else}
				<div class="key-row">
					<code class="key-display">{apiKey ? apiKey.slice(0, 16) + '...' + apiKey.slice(-8) : 'No key generated'}</code>
					<div class="key-actions">
						<button onclick={copyKey} disabled={!apiKey} class="btn-sm">
							{copied ? 'Copied!' : 'Copy'}
						</button>
						<button onclick={regenerate} disabled={regenerating} class="btn-sm danger">
							{regenerating ? 'Generating...' : 'Regenerate'}
						</button>
					</div>
				</div>
			{/if}
		</div>
	</div>

	<!-- Telegram — full width -->
	<div class="section">
		<h3>Telegram Notifications</h3>
		<p class="desc">
			Receive task notifications via Telegram.
			Open <code>@official_faibot</code> on Telegram and click Start to get your verification code.
		</p>

		{#if telegramStatus === null}
			<p class="muted">Loading...</p>
		{:else if !telegramStatus.connected}
			<div class="telegram-form">
				<div class="input-row">
					<span class="prompt">&gt; verification code</span>
					<input
						type="text"
						placeholder="6-digit code"
						bind:value={telegramCode}
						maxlength="6"
						disabled={telegramLoading}
					/>
					<button onclick={verifyTelegram} disabled={telegramLoading || !telegramCode.trim()} class="btn-sm primary">
						{telegramLoading ? 'Verifying...' : 'Verify'}
					</button>
				</div>
				{#if telegramError}
					<p class="error">{telegramError}</p>
				{/if}
				{#if telegramSuccess}
					<p class="success">{telegramSuccess}</p>
				{/if}
			</div>
		{:else}
			<div class="telegram-connected">
				<p class="status">Notifications active ✓</p>
				<p class="chat-id">Chat ID: {telegramStatus.chat_id}</p>
				<button onclick={unsubscribeTelegram} disabled={telegramLoading} class="btn-sm danger">
					{telegramLoading ? 'Unsubscribing...' : 'Unsubscribe'}
				</button>
				{#if telegramError}
					<p class="error">{telegramError}</p>
				{/if}
				{#if telegramSuccess}
					<p class="success">{telegramSuccess}</p>
				{/if}
			</div>
		{/if}
	</div>
</div>

<style>
	.settings {
		max-width: 960px;
		margin: 24px 32px;
	}

	.settings > * + * {
		margin-top: 16px;
	}

	h2 {
		color: var(--text-primary);
		font-size: 0.95rem;
		margin: 0 0 20px;
	}

	h2::before {
		content: '$ ';
		color: var(--accent-green);
	}

	/* Section base */
	.section {
		background: var(--bg-surface);
		border: 1px solid var(--border-default);
		padding: 18px 20px;
		border-radius: 4px;
	}

	h3 {
		color: var(--text-bright);
		font-size: 0.8rem;
		margin: 0 0 8px;
	}

	h3::before {
		content: '$ ';
		color: var(--accent-green);
		font-weight: 400;
	}

	.desc,
	.cross-link {
		color: var(--text-secondary);
		font-size: 0.7rem;
	}

	.desc {
		margin: 0 0 14px;
		line-height: 1.5;
	}

	.desc code {
		background: var(--bg-input);
		padding: 1px 5px;
		font-size: 0.7rem;
		color: var(--text-primary);
		border-radius: 2px;
	}

	.desc .required {
		color: var(--accent-red-bg);
		font-weight: 600;
	}

	/* Shared button base */
	.btn-sm {
		background: var(--border-subtle);
		color: var(--text-bright);
		border: 1px solid var(--border-default);
		padding: 5px 12px;
		font-size: 0.7rem;
		cursor: pointer;
		font-family: inherit;
		transition: background 0.12s;
		border-radius: 3px;
	}

	.btn-sm:hover:not(:disabled) {
		background: var(--border-default);
	}

	.btn-sm:disabled {
		opacity: 0.5;
	}

	.btn-sm.danger:hover:not(:disabled) {
		background: var(--accent-red-bg);
		border-color: var(--accent-red-bg);
		color: var(--text-on-accent);
	}

	.btn-sm.primary {
		background: var(--accent-green);
		color: var(--text-inverse);
		border-color: var(--accent-green);
	}

	.btn-sm.primary:hover:not(:disabled) {
		background: var(--accent-green-hover);
	}

	/* Skill Level hero */
	.section-skill {
		padding: 24px 24px 20px;
		border: 1px solid var(--border-default);
		border-left: 4px solid var(--accent-green);
		background: var(--bg-surface);
		position: relative;
	}

	.section-skill::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		height: 2px;
		background: linear-gradient(90deg, var(--accent-green), transparent);
	}

	.section-skill h3 {
		font-size: 0.9rem;
		color: var(--text-primary);
	}

	.section-skill-download {
		border: 1px dashed var(--border-default);
	}

	.cross-link {
		margin-top: 12px;
		padding-top: 12px;
		border-top: 1px solid var(--border-subtle);
	}

	.cross-link a {
		color: var(--accent-blue);
		text-decoration: none;
	}

	.cross-link.cli {
		margin-top: 0;
		padding-top: 0;
		border-top: 0;
		margin-bottom: 14px;
	}

	/* 2-col grid for AI Agent Skill + CLI API Key */
	.agent-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 16px;
		align-items: start;
	}

	/* Skill level */
	.skill-options {
		display: flex;
		flex-direction: column;
		gap: 8px;
		margin-bottom: 14px;
	}

	.skill-option {
		display: flex;
		align-items: center;
		gap: 12px;
		background: var(--bg-surface);
		border: 1px solid var(--border-default);
		border-left: 3px solid transparent;
		border-radius: 4px;
		padding: 12px;
		cursor: pointer;
		transition: border-color 0.15s, background 0.15s;
	}

	.skill-option:hover {
		border-color: var(--border-hover);
	}

	.skill-option:focus-within {
		border-color: var(--accent-blue);
		outline: 2px solid var(--accent-blue);
		outline-offset: 2px;
	}

	.skill-option.selected {
		border-color: var(--accent-green);
		border-left: 3px solid var(--accent-green);
		background: rgba(35, 134, 54, 0.06);
	}

	.skill-option input {
		position: absolute;
		opacity: 0;
		width: 0;
		height: 0;
	}

	.skill-icon {
		font-size: 1.1rem;
		flex-shrink: 0;
		line-height: 1;
	}

	.skill-text {
		display: flex;
		flex-direction: column;
		gap: 2px;
		min-width: 0;
	}

	.skill-label {
		font-size: 0.8rem;
		color: var(--text-primary);
		font-weight: 600;
	}

	.skill-desc {
		font-size: 0.68rem;
		color: var(--text-secondary);
		line-height: 1.4;
	}

	.skill-save-row {
		display: flex;
		align-items: center;
		gap: 10px;
	}

	.muted {
		color: var(--text-muted);
		font-size: 0.75rem;
	}

	.key-row {
		display: flex;
		align-items: center;
		gap: 12px;
		flex-wrap: wrap;
	}

	.key-display {
		flex: 1;
		min-width: 0;
		background: var(--bg-primary);
		color: var(--accent-green-dim);
		padding: 6px 10px;
		font-size: 0.7rem;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
		border: 1px solid var(--border-subtle);
		border-radius: 3px;
	}

	.key-actions {
		display: flex;
		gap: 6px;
		flex-shrink: 0;
	}

	.telegram-form,
	.telegram-connected {
		margin-top: 8px;
	}

	.input-row {
		display: flex;
		align-items: center;
		gap: 8px;
		flex-wrap: wrap;
	}

	.prompt {
		font-size: 0.7rem;
		flex-shrink: 0;
	}

	.prompt,
	.telegram-connected .status {
		color: var(--accent-green);
	}

	.input-row input {
		background: var(--bg-primary);
		color: var(--text-bright);
		border: 1px solid var(--border-default);
		padding: 5px 10px;
		font-size: 0.7rem;
		font-family: inherit;
		width: 80px;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.input-row input:focus {
		outline: none;
		border-color: var(--accent-green);
	}

	.input-row input:disabled {
		opacity: 0.5;
	}

	.telegram-connected .status {
		font-size: 0.75rem;
		margin: 0 0 4px;
	}

	.telegram-connected .chat-id {
		color: var(--text-secondary);
		font-size: 0.7rem;
		margin: 0 0 10px;
	}

	.error,
	.success {
		font-size: 0.7rem;
		margin: 6px 0 0;
	}

	.error {
		color: var(--accent-red-bg);
	}

	.success {
		color: var(--accent-green);
	}

	/* Skill download */
	.skill-download {
		display: flex;
		align-items: center;
		gap: 10px;
		flex-wrap: wrap;
	}

	.download-btn {
		padding: 8px 16px;
		font-size: 0.75rem;
		font-weight: 600;
		flex-shrink: 0;
		white-space: nowrap;
	}

	.or-divider {
		color: var(--border-hover);
		font-size: 0.65rem;
	}

	.skill-cmd {
		flex: 1;
		min-width: 0;
		background: var(--bg-primary);
		color: var(--text-bright);
		padding: 8px 10px;
		font-size: 0.65rem;
		border: 1px solid var(--border-subtle);
		word-break: break-all;
		line-height: 1.5;
		border-radius: 3px;
	}

	.copy-btn {
		flex-shrink: 0;
		white-space: nowrap;
	}

	/* Mobile Responsive */
	@media (max-width: 767px) {
		.settings {
			margin: 16px;
		}

		.agent-grid {
			display: flex;
			flex-direction: column;
		}

		.btn-sm {
			min-height: 44px;
			font-size: 16px;
			padding: 12px 16px;
		}

		.key-row {
			flex-direction: column;
			align-items: stretch;
		}

		.key-display {
			width: 100%;
		}

		.key-actions {
			justify-content: stretch;
		}

		.key-actions .btn-sm {
			flex: 1;
		}

		.skill-download {
			flex-direction: column;
			align-items: stretch;
		}

		.skill-cmd {
			width: 100%;
		}

		.input-row {
			flex-direction: column;
			align-items: stretch;
		}

		.input-row input {
			width: 100%;
			box-sizing: border-box;
			font-size: 16px;
			padding: 12px 10px;
		}
	}
</style>
