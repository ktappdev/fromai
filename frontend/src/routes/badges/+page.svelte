<script lang="ts">
	import { pb } from '$lib/pocketbase.js';
	import { BADGE_CATALOG } from '$lib/gamification.js';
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
	<h1>$ Badges</h1>
	<p class="subtitle">{earnedCount} of {totalCount} earned</p>

	{#if loading}
		<p class="loading">Loading...</p>
	{:else if error}
		<p class="error">{error}</p>
	{:else}
		<div class="stats-row">
			<div class="stat-card">
				<span class="stat-icon">🔥</span>
				<span class="stat-label">streak</span>
				<span class="stat-value">{userStats?.current_streak ?? 0}</span>
			</div>
			<div class="stat-card">
				<span class="stat-icon">✓</span>
				<span class="stat-label">completed</span>
				<span class="stat-value">{userStats?.total_tasks_completed ?? 0}</span>
			</div>
			<div class="stat-card">
				<span class="stat-icon">🏆</span>
				<span class="stat-label">badges</span>
				<span class="stat-value">{earnedCount}</span>
			</div>
			<div class="stat-card">
				<span class="stat-icon">⬆</span>
				<span class="stat-label">level</span>
				<span class="stat-value">{userStats?.level ?? 1}</span>
			</div>
		</div>

		{#if allEarned}
			<div class="hero">
				<span class="hero-icon">🎉</span>
				<p class="hero-title">All badges earned!</p>
				<p class="hero-desc">You've unlocked every badge in the collection. Legendary.</p>
			</div>
		{:else if earned.length === 0 && inProgress.length === 0}
			<div class="hero">
				<span class="hero-icon">🎯</span>
				<p class="hero-title">No badges yet</p>
				<p class="hero-desc">
					Complete your first task to earn First Steps — then keep going to unlock more.
				</p>
				<a class="hero-cta" href="/">View your tasks</a>
			</div>
		{/if}

		{#if earned.length > 0}
			<h2>$ Earned ({earned.length})</h2>
			<div class="grid">
				{#each earned as badge, i}
					<div class="card earned-card" style="animation-delay: {i * 40}ms">
						<div class="card-top">
							<span class="card-icon">{badge.icon}</span>
							<span class="earned-pill">✓ Earned</span>
						</div>
						<h3 class="card-name">{badge.name}</h3>
						<p class="card-desc">{badge.description}</p>
					</div>
				{/each}
			</div>
		{/if}

		{#if inProgress.length > 0}
			<h2>$ In Progress ({inProgress.length})</h2>

			{#if nextUp}
				<div class="featured">
					<div class="featured-top">
						<span class="featured-icon">{nextUp.icon}</span>
						<h3 class="featured-name">{nextUp.name}</h3>
					</div>
					<p class="featured-desc">{nextUp.description}</p>
					<span class="next-label">Next up</span>
					<div class="bar-row">
						<div class="progress-bar featured-bar">
							<div class="progress-fill featured-fill" style="width: {pct(nextUp)}%"></div>
						</div>
						<span class="featured-progress-text">{nextUp.progress!.current}/{nextUp.progress!.target}</span>
					</div>
				</div>
			{/if}

			{#if otherInProgress.length > 0}
				<div class="grid">
					{#each otherInProgress as badge, i}
						<div class="card progress-card" style="animation-delay: {i * 40}ms">
							<div class="card-top">
								<span class="card-icon">{badge.icon}</span>
							</div>
							<h3 class="card-name">{badge.name}</h3>
							<p class="card-desc">{badge.description}</p>
							<div class="bar-row">
								<div class="progress-bar">
									<div class="progress-fill progress-fill-blue" style="width: {pct(badge)}%"></div>
								</div>
								<span class="progress-text">{badge.progress!.current}/{badge.progress!.target}</span>
							</div>
						</div>
					{/each}
				</div>
			{/if}
		{/if}

		{#if locked.length > 0}
			<h2>$ Locked ({locked.length})</h2>
			<div class="grid">
				{#each locked as badge, i}
					<div class="card locked-card" style="animation-delay: {i * 40}ms">
						<div class="card-top">
							<span class="card-icon locked-icon">{badge.icon}</span>
						</div>
						<h3 class="card-name locked-name">{badge.name}</h3>
						<p class="card-desc locked-desc">{badge.description}</p>
						<span class="locked-label">🔒 Locked</span>
					</div>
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
		font-family: 'SF Mono', Monaco, monospace;
	}
	h1 { color: #238636; font-size: 1.1rem; margin: 0; }
	.subtitle { font-size: 0.75rem; color: #8b949e; margin: 4px 0 24px; }
	h2 { color: #238636; font-size: 0.85rem; margin: 28px 0 12px; }
	.loading, .error { font-size: 0.8rem; margin: 0; }
	.loading { color: #8b949e; }
	.error { color: #f85149; }

	/* Stats row */
	.stats-row { display: flex; gap: 12px; margin-bottom: 4px; }
	.stat-card {
		flex: 1; display: flex; flex-direction: column; gap: 4px;
		background: #0d1117; border: 1px solid #30363d; border-radius: 8px;
		padding: 16px; transition: border-color 0.15s ease;
	}
	.stat-card:hover { border-color: #238636; }
	.stat-icon { font-size: 1.5rem; line-height: 1; }
	.stat-label { font-size: 0.7rem; color: #8b949e; margin-top: 6px; }
	.stat-value { font-size: 0.95rem; color: #e2e8f0; font-weight: bold; }

	/* Shared card + grid */
	.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 12px; }
	.card { display: flex; flex-direction: column; border-radius: 8px; animation: fadeUp 0.3s ease both; }
	.card-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
	.card-icon { font-size: 1.3rem; line-height: 1; }
	.card-name { font-size: 0.8rem; color: #e2e8f0; margin: 0 0 4px; }
	.card-desc { font-size: 0.7rem; color: #8b949e; margin: 0 0 10px; line-height: 1.4; flex: 1; }
	@keyframes fadeUp { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

	/* Earned */
	.earned-card {
		background: #0d1117; border: 1px solid #238636; padding: 16px;
		transition: border-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
	}
	.earned-card:hover { border-color: #3fb950; transform: translateY(-2px); box-shadow: 0 4px 12px rgba(35,134,54,0.15); }
	.earned-pill { background: rgba(35,134,54,0.15); color: #3fb950; padding: 4px 10px; border-radius: 4px; font-size: 0.7rem; font-weight: bold; }

	/* Featured next-up */
	.featured { background: #0d1117; border: 2px solid #238636; border-radius: 8px; padding: 20px; margin-bottom: 12px; animation: fadeUp 0.3s ease both; }
	.featured-top { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
	.featured-icon { font-size: 1.8rem; line-height: 1; }
	.featured-name { font-size: 0.95rem; color: #e2e8f0; font-weight: bold; margin: 0; }
	.featured-desc { font-size: 0.75rem; color: #8b949e; margin: 0 0 14px; line-height: 1.4; }
	.next-label { display: block; font-size: 0.65rem; color: #238636; text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }

	/* Progress bars */
	.bar-row { display: flex; align-items: center; gap: 8px; }
	.progress-bar { flex: 1; height: 6px; background: #21262d; border-radius: 3px; overflow: hidden; }
	.progress-fill { height: 100%; background: #58a6ff; border-radius: 3px; transition: width 0.4s ease; }
	.progress-fill-blue { background: #58a6ff; }
	.progress-text { font-size: 0.65rem; color: #8b949e; flex-shrink: 0; min-width: 36px; text-align: right; }
	.featured-bar { height: 8px; border-radius: 4px; }
	.featured-fill { background: #238636; border-radius: 4px; }
	.featured-progress-text { font-size: 0.8rem; color: #e2e8f0; font-weight: bold; flex-shrink: 0; text-align: right; min-width: 44px; }

	/* In-progress cards */
	.progress-card { background: #161b22; border: 1px solid #30363d; padding: 14px; transition: border-color 0.15s ease; }
	.progress-card:hover { border-color: #58a6ff; }

	/* Locked cards */
	.locked-card { background: #161b22; border: 1px solid #21262d; padding: 14px; transition: border-color 0.15s ease; }
	.locked-card:hover { border-color: #30363d; }
	.locked-icon { opacity: 0.3; filter: grayscale(1); transform: scale(0.9); transition: opacity 0.15s ease; }
	.locked-card:hover .locked-icon { opacity: 0.5; }
	.locked-name { color: #6e7681; }
	.locked-desc { color: #484f58; }
	.locked-label { font-size: 0.7rem; color: #484f58; }

	/* Hero empty state */
	.hero { background: #0d1117; border: 1px dashed #30363d; border-radius: 12px; padding: 32px; display: flex; flex-direction: column; align-items: center; text-align: center; gap: 8px; margin: 4px 0 8px; animation: fadeUp 0.3s ease both; }
	.hero-icon { font-size: 2rem; line-height: 1; }
	.hero-title { font-size: 1rem; color: #e2e8f0; font-weight: bold; margin: 0; }
	.hero-desc { font-size: 0.8rem; color: #8b949e; margin: 0; line-height: 1.5; }
	.hero-cta { display: inline-block; background: #238636; color: #000; padding: 8px 20px; border-radius: 6px; font-size: 0.85rem; font-weight: bold; text-decoration: none; margin-top: 8px; transition: background 0.15s ease; }
	.hero-cta:hover { background: #3fb950; }

	.back-link { margin-top: 24px; }
	.back-link a { font-size: 0.75rem; color: #58a6ff; text-decoration: none; display: inline-block; padding: 12px 8px; margin: -12px -8px; }
	.back-link a:hover { text-decoration: underline; }

	@media (max-width: 767px) {
		.badges-page { margin: 16px; }
		.stats-row { flex-direction: column; gap: 8px; }
		.grid { grid-template-columns: 1fr; }
		.back-link a { font-size: 16px; padding: 16px 8px; margin: -16px -8px; }
		.hero-cta { min-height: 44px; display: inline-flex; align-items: center; }
	}
</style>
