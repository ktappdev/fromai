<script lang="ts">
	import { pb } from '$lib/pocketbase.js';
	import { BADGE_CATALOG } from '$lib/gamification.js';
	import StatCard from '$lib/components/StatCard.svelte';
	import ProgressBar from '$lib/components/ProgressBar.svelte';
	import EmptyState from '$lib/components/EmptyState.svelte';
	import BadgeCard from '$lib/components/BadgeCard.svelte';
	import { onMount } from 'svelte';

	let userStats = $state<any>(null);
	let loading = $state(true);
	let error = $state('');

	onMount(async () => {
		if (!pb.getAuthToken()) {
			window.location.href = '/login';
			return;
		}
		try {
			userStats = await pb.getMyStats();
		} catch (e) {
			error = 'Failed to load badges';
		} finally {
			loading = false;
		}
	});

	// Realtime: badge changes update the page live (re-fetch for fresh progress)
	const statsId = $derived(userStats?.id ?? null);
	$effect(() => {
		if (!statsId) return;
		let unsub: (() => Promise<void>) | null = null;
		pb.subscribeToUserStats(statsId, () => {
			pb.getMyStats().then((s) => (userStats = s)).catch(() => {});
		}).then((u) => {
			unsub = u;
		});
		return () => {
			if (unsub) unsub();
		};
	});

	const earnedIds = $derived<Set<string>>(new Set(userStats?.badges ?? []));

	const badgeProgress = $derived(() => {
		const catalog = userStats?.badge_catalog ?? [];

		return BADGE_CATALOG.map((badge) => {
			const earned = earnedIds.has(badge.id);
			let progress: { current: number; target: number } | null = null;

			if (!earned) {
				const entry = catalog.find((b: any) => b?.id === badge.id);
				if (entry) {
					progress = {
						current: entry.progress ?? 0,
						target: entry.target ?? 1
					};
				}
			}

			return { ...badge, earned, progress };
		});
	});

	const earned = $derived(badgeProgress().filter((b) => b.earned));
	const inProgress = $derived(
		badgeProgress().filter((b) => !b.earned && b.progress && b.progress.current > 0)
	);
	const locked = $derived(
		badgeProgress().filter((b) => !b.earned && (!b.progress || b.progress.current === 0))
	);

	const nextUp = $derived(
		[...inProgress].sort(
			(a, b) => b.progress!.current / b.progress!.target - a.progress!.current / a.progress!.target
		)[0] ?? null
	);
	const otherInProgress = $derived(inProgress.filter((b) => b !== nextUp));

	const earnedCount = $derived(earnedIds.size);
	const totalCount = $derived(BADGE_CATALOG.length);
	const allEarned = $derived(earnedCount === totalCount);

	function pct(b: any): number {
		if (!b.progress || b.progress.target <= 0) return 0;
		return Math.min(100, Math.round((b.progress.current / b.progress.target) * 100));
	}
</script>

<div class="badges-page">
	<h1>Badges</h1>
	<p class="subtitle">{earnedCount} of {totalCount} earned</p>

	{#if loading}
		<p class="loading">Loading...</p>
	{:else if error}
		<p class="error">{error}</p>
	{:else}
		<div class="stats-row">
			<StatCard icon="🔥" label="streak" value={userStats?.current_streak ?? 0} />
			<StatCard icon="✓" label="completed" value={userStats?.total_tasks_completed ?? 0} />
			<StatCard icon="🏆" label="badges" value={earnedCount} />
			<StatCard icon="⬆" label="level" value={userStats?.level ?? 1} />
		</div>

		{#if allEarned}
			<EmptyState
				icon="🎉"
				title="All badges earned!"
				description="You've unlocked every badge in the collection. Legendary."
			/>
		{:else if earned.length === 0 && inProgress.length === 0}
			<EmptyState
				icon="🎯"
				title="No badges yet"
				description="Complete your first task to earn First Steps — then keep going to unlock more."
				ctaHref="/"
				ctaText="View your tasks"
			/>
		{/if}

		{#if earned.length > 0}
			<h2>Earned ({earned.length})</h2>
			<div class="grid">
				{#each earned as badge, i}
					<BadgeCard {badge} delay={i * 40} />
				{/each}
			</div>
		{/if}

		{#if inProgress.length > 0}
			<h2>In Progress ({inProgress.length})</h2>

			{#if nextUp}
				<div class="featured">
					<div class="featured-top">
						<span class="featured-icon">{nextUp.icon}</span>
						<h3 class="featured-name">{nextUp.name}</h3>
					</div>
					<p class="featured-desc">{nextUp.description}</p>
					<span class="next-label">Next up</span>
					<ProgressBar value={pct(nextUp)} size="lg" text={`${nextUp.progress!.current}/${nextUp.progress!.target}`} />
				</div>
			{/if}

			{#if otherInProgress.length > 0}
				<div class="grid">
					{#each otherInProgress as badge, i}
						<BadgeCard {badge} delay={i * 40} />
					{/each}
				</div>
			{/if}
		{/if}

		{#if locked.length > 0}
			<h2>Locked ({locked.length})</h2>
			<div class="grid">
				{#each locked as badge, i}
					<BadgeCard {badge} delay={i * 40} />
				{/each}
			</div>
		{/if}

		<div class="back-link">
			<a href="/">← back to dashboard</a>
		</div>
	{/if}
</div>

<style>
	.badges-page {
		max-width: 800px;
		margin: 24px 32px;
	}

	h1 { color: var(--accent-green); font-size: 1.1rem; margin: 0; }
	h1::before { content: '$ '; }
	.subtitle { font-size: 0.75rem; color: var(--text-secondary); margin: 4px 0 24px; }
	h2 { color: var(--accent-green); font-size: 0.85rem; margin: 28px 0 12px; }
	h2::before { content: '$ '; font-weight: 400; }

	.loading, .error { font-size: 0.8rem; margin: 0; }
	.loading { color: var(--text-secondary); }
	.error { color: var(--accent-red); }

	/* Stats row */
	.stats-row { display: flex; gap: 12px; margin-bottom: 4px; }

	/* Grid */
	.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 12px; }

	/* Featured next-up */
	.featured {
		background: var(--bg-surface);
		border: 2px solid var(--accent-green);
		border-left: 4px solid var(--accent-green);
		border-radius: var(--radius-default);
		padding: 20px;
		margin-bottom: 12px;
		animation: fadeUp 0.3s ease both;
	}
	.featured-top { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
	.featured-icon { font-size: 1.8rem; line-height: 1; }
	.featured-name { font-size: 0.95rem; color: var(--text-primary); font-weight: 700; margin: 0; }
	.featured-desc { font-size: 0.75rem; color: var(--text-secondary); margin: 0 0 14px; line-height: 1.4; }
	.next-label { display: block; font-size: 0.65rem; color: var(--accent-green); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }

	.back-link { margin-top: 24px; }
	.back-link a { font-size: 0.75rem; color: var(--accent-blue); text-decoration: none; display: inline-block; padding: 12px 8px; margin: -12px -8px; }
	.back-link a:hover { text-decoration: underline; }

	@media (max-width: 767px) {
		.badges-page { margin: 16px; }
		.stats-row { flex-direction: column; gap: 8px; }
		.grid { grid-template-columns: 1fr; }
		.back-link a { font-size: 16px; padding: 16px 8px; margin: -16px -8px; }
		.featured { padding: 16px; }
	}
</style>
