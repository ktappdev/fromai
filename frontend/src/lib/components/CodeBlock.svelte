<script lang="ts">
	// Terminal-style command block with optional copy button
	let {
		command,
		prompt = '$',
		copy = false,
		copyId
	}: { command: string; prompt?: string; copy?: boolean; copyId?: string } = $props();

	let copied = $state<string | null>(null);

	async function copyCommand() {
		try {
			await navigator.clipboard.writeText(command);
			copied = copyId ?? command;
			setTimeout(() => (copied = null), 2000);
		} catch (e) {
			console.error('Failed to copy', e);
		}
	}
</script>

<div class="code-block">
	<span class="prompt">{prompt}</span>
	<code>{command}</code>
	{#if copy}
		<button onclick={copyCommand} class="copy-btn" aria-label="Copy command" title="Copy">
			{copied === (copyId ?? command) ? '✓' : '📋'}
		</button>
	{/if}
</div>

<style>
	.code-block {
		display: flex;
		align-items: center;
		gap: 10px;
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		padding: 8px 12px;
		margin-bottom: 6px;
		border-radius: 3px;
	}

	.code-block:last-child {
		margin-bottom: 0;
	}

	.prompt {
		color: var(--accent-green);
		font-size: 0.75rem;
		flex-shrink: 0;
		font-family: var(--font-mono);
	}

	.code-block code {
		flex: 1;
		color: var(--text-primary);
		font-size: 0.75rem;
		overflow-x: auto;
		white-space: nowrap;
		font-family: var(--font-mono);
	}

	.copy-btn {
		background: transparent;
		border: none;
		color: var(--text-secondary);
		padding: 2px 6px;
		font-size: 0.8rem;
		cursor: pointer;
		flex-shrink: 0;
		transition: color var(--t-fast);
		font-family: var(--font-mono);
	}

	.copy-btn:hover {
		color: var(--text-bright);
	}
</style>
