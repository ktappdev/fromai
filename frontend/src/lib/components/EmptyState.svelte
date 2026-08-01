<script lang="ts">
	// Standardized empty state — dashed terminal hero
	let {
		icon,
		title,
		description,
		ctaHref,
		ctaText
	}: { icon?: string; title: string; description?: string; ctaHref?: string; ctaText?: string } = $props();
</script>

<div class="hero">
	{#if icon}<span class="hero-icon">{icon}</span>{/if}
	<p class="hero-title">{title}</p>
	{#if description}<p class="hero-desc">{description}</p>{/if}
	{#if ctaHref && ctaText}
		<a class="hero-cta" href={ctaHref}>{ctaText}</a>
	{/if}
</div>

<style>
	.hero {
		background: var(--bg-surface);
		border: 1px dashed var(--border-default);
		border-radius: var(--radius-default);
		padding: 32px;
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: var(--space-sm);
		margin-bottom: 16px;
		animation: fadeUp 0.3s ease both;
	}

	.hero-icon {
		font-size: 2rem;
		line-height: 1;
	}

	.hero-title {
		font-size: 1rem;
		color: var(--text-primary);
		font-weight: 700;
		margin: 0;
	}

	.hero-desc {
		font-size: 0.8rem;
		color: var(--text-secondary);
		margin: 0;
		line-height: 1.5;
		max-width: 420px;
	}

	.hero-cta {
		display: inline-block;
		background: var(--accent-green);
		color: var(--text-inverse);
		padding: 8px 20px;
		border-radius: var(--radius-default);
		font-size: 0.85rem;
		font-weight: 700;
		text-decoration: none;
		margin-top: var(--space-sm);
		transition: background var(--t-std);
	}

	.hero-cta:hover {
		background: var(--accent-green-dim);
	}
</style>
