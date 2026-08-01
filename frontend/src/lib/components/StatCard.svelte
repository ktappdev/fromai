<script lang="ts">
	import type { Snippet } from 'svelte';

	// Reusable stat display card (dashboard/stats/badges)
	let {
		icon,
		value,
		label,
		meta,
		children
	}: {
		icon?: string;
		value?: string | number;
		label?: string;
		meta?: string;
		children?: Snippet;
	} = $props();
</script>

<div class="stat-card">
	{#if icon}<span class="stat-icon">{icon}</span>{/if}
	{#if value !== undefined && value !== ''}<span class="stat-value">{value}</span>{/if}
	{#if label}<span class="stat-label">{label}</span>{/if}
	{#if meta}<span class="stat-meta">{meta}</span>{/if}
	{@render children?.()}
</div>

<style>
	.stat-card {
		background: var(--bg-surface);
		border: 1px solid var(--border-default);
		border-radius: var(--radius-default);
		padding: 16px;
		display: flex;
		flex-direction: column;
		gap: var(--space-xs);
		transition: border-color var(--t-std);
	}

	.stat-card:hover {
		border-color: var(--accent-green);
	}

	.stat-icon {
		font-size: 1.5rem;
		line-height: 1;
	}

	.stat-value {
		font-size: 1.1rem;
		color: var(--text-primary);
		font-weight: 700;
	}

	.stat-label {
		font-size: 0.7rem;
		color: var(--text-secondary);
	}

	.stat-meta {
		font-size: 0.65rem;
		color: var(--accent-blue);
	}
</style>
