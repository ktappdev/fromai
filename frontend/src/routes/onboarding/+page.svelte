<script lang="ts">
	import { goto } from '$app/navigation';
	import { pb, type SkillLevel } from '$lib/pocketbase.js';
	import { onMount } from 'svelte';

	const LEVELS: { value: SkillLevel; icon: string; label: string; description: string }[] = [
		{
			value: 'beginner',
			icon: '🟢',
			label: 'Beginner',
			description: 'New to programming — guided, smaller tasks',
		},
		{
			value: 'intermediate',
			icon: '🟡',
			label: 'Intermediate',
			description: 'Comfortable with basics — standard difficulty',
		},
		{
			value: 'advanced',
			icon: '🔴',
			label: 'Advanced',
			description: 'Experienced — complex problems, minimal guidance',
		},
	];

	let selected = $state<SkillLevel>('beginner');
	let saving = $state(false);
	let error = $state('');

	onMount(() => {
		if (!pb.getAuthToken()) {
			goto('/login');
		}
	});

	async function continueClicked() {
		if (saving) return;
		saving = true;
		error = '';
		try {
			await pb.setSkillLevel(selected);
			goto('/');
		} catch (e: any) {
			error = e.message || 'Failed to save your level. Please try again.';
			saving = false;
		}
	}

	async function skip() {
		// Skip → defaults to beginner → dashboard
		goto('/');
	}
</script>

<svelte:head>
	<title>Set your level — fromai</title>
</svelte:head>

<div class="onboarding">
	<div class="card">
		<h2>Choose your starting level</h2>
		<p class="subtitle">
			This helps AI agents scope tasks to your skill. You can change it anytime in Settings.
		</p>

		<div class="options">
			{#each LEVELS as level}
				<button
					type="button"
					class="option"
					class:selected={selected === level.value}
					onclick={() => (selected = level.value)}
				>
					<span class="option-icon">{level.icon}</span>
					<span class="option-text">
						<span class="option-label">{level.label}</span>
						<span class="option-desc">{level.description}</span>
					</span>
				</button>
			{/each}
		</div>

		<button type="button" class="continue" onclick={continueClicked} disabled={saving}>
			{saving ? 'Saving...' : 'Continue'}
		</button>
		{#if error}
			<p class="error">{error}</p>
		{/if}
		<button type="button" class="skip" onclick={skip} disabled={saving}>Skip for now</button>
	</div>
</div>

<style>
	.onboarding {
		display: flex;
		align-items: flex-start;
		justify-content: center;
		padding: 48px 16px;
		height: 100%;
		box-sizing: border-box;
		overflow-y: auto;
	}

	.card {
		position: relative;
		background: #0d1117;
		border: 1px solid #30363d;
		border-left: 3px solid #238636;
		padding: 32px;
		width: 100%;
		max-width: 520px;
		border-radius: 4px;
	}

	.card::before {
		content: '$ set your level';
		position: absolute;
		top: -10px;
		left: 12px;
		background: #0d1117;
		padding: 0 6px;
		font-size: 0.7rem;
		color: #238636;
		font-family: 'SF Mono', monospace;
	}

	h2 {
		margin: 0 0 8px;
		color: #e2e8f0;
		font-size: 0.95rem;
		font-weight: 600;
	}

	.subtitle {
		margin: 0 0 24px;
		color: #8b949e;
		font-size: 0.75rem;
		line-height: 1.5;
	}

	.options {
		display: flex;
		flex-direction: column;
		gap: 8px;
		margin-bottom: 20px;
	}

	.option {
		display: flex;
		align-items: center;
		gap: 12px;
		width: 100%;
		text-align: left;
		background: #0d1117;
		border: 1px solid #30363d;
		border-left: 3px solid transparent;
		border-radius: 4px;
		padding: 14px;
		cursor: pointer;
		font-family: inherit;
		color: inherit;
		transition: border-color 0.15s, background 0.15s;
		box-sizing: border-box;
	}

	.option:hover {
		border-color: #484f58;
		background: #161b22;
	}

	.option.selected {
		border-color: #238636;
		border-left: 3px solid #238636;
		background: rgba(35, 134, 54, 0.06);
	}

	.option-icon {
		font-size: 1.2rem;
		flex-shrink: 0;
		line-height: 1;
	}

	.option-text {
		display: flex;
		flex-direction: column;
		gap: 2px;
		min-width: 0;
	}

	.option-label {
		font-size: 0.85rem;
		color: #e2e8f0;
		font-weight: 600;
	}

	.option-desc {
		font-size: 0.7rem;
		color: #8b949e;
		line-height: 1.4;
	}

	.continue {
		width: 100%;
		background: #238636;
		color: #000;
		border: none;
		border-radius: 4px;
		padding: 8px;
		font-size: 0.85rem;
		font-weight: 600;
		cursor: pointer;
		font-family: inherit;
		transition: background 0.15s;
	}

	.continue:hover:not(:disabled) {
		background: #2ea043;
	}

	.continue:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.error {
		color: #f85149;
		font-size: 0.75rem;
		margin: 10px 0 0;
	}

	.skip {
		width: 100%;
		margin-top: 8px;
		background: transparent;
		color: #8b949e;
		border: 1px solid #30363d;
		border-radius: 4px;
		padding: 8px;
		font-size: 0.8rem;
		cursor: pointer;
		font-family: inherit;
		transition: border-color 0.15s, color 0.15s;
	}

	.skip:hover:not(:disabled) {
		border-color: #484f58;
		color: #c9d1d9;
	}

	.skip:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	/* Mobile Responsive */
	@media (max-width: 767px) {
		.onboarding {
			padding: 24px 16px;
		}

		.card {
			padding: 16px;
		}

		.continue,
		.skip {
			min-height: 44px;
			font-size: 16px;
		}
	}
</style>
