<script lang="ts">
	import ProgressBar from './ProgressBar.svelte';

	// Badge card with earned / in-progress / locked variants
	let {
		badge,
		delay = 0
	}: {
		badge: {
			id: string;
			icon: string;
			name: string;
			description: string;
			earned: boolean;
			progress?: { current: number; target: number } | null;
		};
		delay?: number;
	} = $props();

	const prefersReducedMotion =
		typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	let pct = $derived(
		badge.progress && badge.progress.target > 0
			? Math.min(100, Math.round((badge.progress.current / badge.progress.target) * 100))
			: 0
	);

	// Locked = not earned and no progress
	let variant = $derived(badge.earned ? 'earned' : badge.progress && badge.progress.current > 0 ? 'progress' : 'locked');
</script>

<div class="card {variant}-card" style="animation-delay: {prefersReducedMotion ? 0 : delay}ms">
	<div class="card-top">
		<span class="card-icon" class:locked-icon={variant === 'locked'}>{badge.icon}</span>
		{#if variant === 'earned'}
			<span class="earned-pill">✓ Earned</span>
		{:else if variant === 'locked'}
			<span class="locked-label">🔒 Locked</span>
		{/if}
	</div>
	<h3 class="card-name" class:locked-name={variant === 'locked'}>{badge.name}</h3>
	<p class="card-desc" class:locked-desc={variant === 'locked'}>{badge.description}</p>
	{#if variant === 'progress'}
		<ProgressBar value={pct} color="blue" text={`${badge.progress!.current}/${badge.progress!.target}`} />
	{/if}
</div>

<style>
	.card {
		display: flex;
		flex-direction: column;
		border-radius: var(--radius-default);
		animation: fadeUp 0.3s ease both;
	}

	.card-top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 10px;
	}

	.card-icon {
		font-size: 1.3rem;
		line-height: 1;
	}

	.card-name {
		font-size: 0.8rem;
		color: var(--text-primary);
		margin: 0 0 4px;
		font-weight: 600;
	}

	.card-desc {
		font-size: 0.7rem;
		color: var(--text-secondary);
		margin: 0 0 10px;
		line-height: 1.4;
		flex: 1;
	}

	/* Earned */
	.earned-card {
		background: var(--bg-surface);
		border: 1px solid var(--accent-green);
		border-left: 3px solid var(--accent-green);
		padding: 16px;
		transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
	}

	.earned-card:hover {
		border-color: var(--accent-green-dim);
		transform: translateY(-2px);
		box-shadow: var(--shadow-card-hover);
	}

	.earned-pill {
		background: rgba(35, 134, 54, 0.15);
		color: var(--accent-green-dim);
		padding: 4px 10px;
		border-radius: 3px;
		font-size: 0.7rem;
		font-weight: 700;
		letter-spacing: 0.5px;
	}

	/* In-progress */
	.progress-card {
		background: var(--bg-elevated);
		border: 1px solid var(--border-default);
		padding: 14px;
		transition: border-color var(--t-std);
	}

	.progress-card:hover {
		border-color: var(--accent-blue);
	}

	/* Locked */
	.locked-card {
		background: var(--bg-elevated);
		border: 1px solid var(--surface-2);
		padding: 14px;
		transition: border-color var(--t-std);
	}

	.locked-card:hover {
		border-color: var(--border-default);
	}

	.locked-icon {
		opacity: 0.3;
		filter: grayscale(1);
		transform: scale(0.9);
		transition: opacity var(--t-std);
	}

	.locked-card:hover .locked-icon {
		opacity: 0.5;
	}

	.locked-name {
		color: var(--text-secondary);
	}

	.locked-desc {
		color: var(--text-secondary);
	}

	.locked-label {
		font-size: 0.7rem;
		color: var(--text-secondary);
		text-transform: uppercase;
		letter-spacing: 0.5px;
	}
</style>
