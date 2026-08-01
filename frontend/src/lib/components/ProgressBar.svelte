<script lang="ts">
	// Terminal-style progress bar. Colors: 'green' | 'blue'. Sizes: 'sm' | 'md' | 'lg'.
	let {
		value = 0,
		color = 'green',
		size = 'md',
		text
	}: { value?: number; color?: 'green' | 'blue'; size?: 'sm' | 'md' | 'lg'; text?: string } = $props();

	const pct = $derived(Math.min(100, Math.max(0, value)));
	const trackClass = $derived(size === 'lg' ? 'track lg' : size === 'sm' ? 'track sm' : 'track');
	const fillClass = $derived(color === 'blue' ? 'fill blue' : size === 'lg' ? 'fill lg' : 'fill');
</script>

<div class="bar-row">
	<div class={trackClass}>
		<div class={fillClass} style="width: {pct}%"></div>
	</div>
	{#if text}
		<span class:bar-text-lg={size === 'lg'} class="bar-text">{text}</span>
	{/if}
</div>

<style>
	.bar-row {
		display: flex;
		align-items: center;
		gap: var(--space-sm);
	}

	.track {
		flex: 1;
		height: 6px;
		background: var(--surface-2);
		border-radius: 2px;
		overflow: hidden;
	}

	.track.sm {
		height: 4px;
		border-radius: 2px;
	}

	.track.lg {
		height: 8px;
		border-radius: 3px;
	}

	.fill {
		height: 100%;
		background: var(--accent-green);
		border-radius: 2px;
		transition: width 0.4s ease;
	}

	.fill.blue {
		background: var(--accent-blue);
		border-radius: 2px;
	}

	.fill.lg {
		background: var(--accent-green);
		border-radius: 3px;
	}

	.bar-text {
		font-size: 0.65rem;
		color: var(--text-secondary);
		flex-shrink: 0;
		min-width: 36px;
		text-align: right;
	}

	.bar-text-lg {
		font-size: 0.8rem;
		color: var(--text-primary);
		font-weight: 700;
		min-width: 44px;
	}
</style>
