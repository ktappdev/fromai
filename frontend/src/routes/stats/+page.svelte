<script lang="ts">
	import { pb } from '$lib/pocketbase.js';
	import { BADGE_CATALOG } from '$lib/gamification.js';
	import StatCard from '$lib/components/StatCard.svelte';
	import ProgressBar from '$lib/components/ProgressBar.svelte';
	import EmptyState from '$lib/components/EmptyState.svelte';
	import { onMount } from 'svelte';

	let tasks = $state<any[]>([]);
	let userStats = $state<any>(null);
	let loading = $state(true);
	let error = $state('');

	onMount(async () => {
		if (!pb.getAuthToken()) { window.location.href = '/login'; return; }
		try {
			const [tasksData, statsData] = await Promise.all([pb.listTasks(), pb.getMyStats()]);
			tasks = tasksData;
			userStats = statsData;
		} catch (e) { error = 'Failed to load data'; }
		finally { loading = false; }
	});

	const currentStreak = $derived(userStats?.current_streak ?? 0);
	const totalCompleted = $derived(userStats?.total_tasks_completed ?? 0);
	const earnedBadgeCount = $derived((userStats?.badges ?? []).length);
	const newlyEarned = $derived(userStats?.newly_earned_badges ?? []);
	const lastActive = $derived(userStats?.last_activity_date ?? '');
	const xp = $derived(userStats?.xp ?? 0);
	const level = $derived(userStats?.level ?? 1);
	const xpForNext = $derived(level * 500);
	const xpPct = $derived(Math.min(100, ((xp % 500) / 500) * 100));
	const levelTitle = $derived(level === 1 ? 'Novice' : level === 2 ? 'Apprentice' : level === 3 ? 'Adept' : level === 4 ? 'Expert' : 'Master');
	const streakMeta = $derived(lastActive ? `Last active: ${formatDate(lastActive)}` : '');

	const heatmapWeeks = $derived(() => {
		const dateCounts: Record<string, number> = {};
		tasks.filter(t => t.status === 'completed' && t.completed_at).forEach(t => {
			dateCounts[new Date(t.completed_at).toISOString().slice(0, 10)] = (dateCounts[new Date(t.completed_at).toISOString().slice(0, 10)] || 0) + 1;
		});
		const today = new Date(); today.setHours(0, 0, 0, 0);
		const start = new Date(today); start.setDate(start.getDate() - 89);
		const dow = start.getDay();
		start.setDate(start.getDate() + (dow === 0 ? -6 : 1 - dow));
		const weeks = [];
		const cursor = new Date(start);
		while (cursor <= today) {
			const week = [];
			for (let i = 0; i < 7; i++) {
				const key = cursor.toISOString().slice(0, 10);
				const count = dateCounts[key] || 0;
				week.push({ date: key, count, level: count === 0 ? 0 : count === 1 ? 1 : count <= 3 ? 2 : 3, label: count === 0 ? '' : `${count} completion${count !== 1 ? 's' : ''}` });
				cursor.setDate(cursor.getDate() + 1);
			}
			weeks.push(week);
		}
		return weeks;
	});

	const gradeValue = (g: string): number => ({ A: 4, B: 3, C: 2, D: 1, F: 0 }[g] ?? 0);
	const completedTasks = $derived(tasks.filter(t => t.status === 'completed' && t.grade));
	const avgGrade = $derived(completedTasks.length > 0 ? completedTasks.reduce((s, t) => s + gradeValue(t.grade), 0) / completedTasks.length : 0);
	const gradeDistribution = $derived(() => {
		const grades = ['A', 'B', 'C', 'D', 'F'];
		const counts = grades.map(g => ({ grade: g, count: completedTasks.filter(t => t.grade === g).length }));
		const max = Math.max(...counts.map(c => c.count), 1);
		return counts.map(c => ({ ...c, bar: '█'.repeat(Math.round((c.count / max) * 20)).padEnd(20, '░') }));
	});
	const languageBreakdown = $derived(() => {
		const counts: Record<string, number> = {};
		tasks.forEach(t => { counts[t.language || 'unknown'] = (counts[t.language || 'unknown'] || 0) + 1; });
		return Object.entries(counts).map(([lang, count]) => ({ lang, count })).sort((a, b) => b.count - a.count);
	});
	const recentTasks = $derived(() => [...completedTasks].sort((a, b) => new Date(b.completed_at).getTime() - new Date(a.completed_at).getTime()).slice(0, 5));
	const gradeColor = (g: string): string => ({ A: '#3fb950', B: '#58a6ff', C: '#d29922', D: '#f0883e', F: '#f85149' }[g] ?? '#8b949e');
	function formatDate(d: string): string {
		if (!d) return '';
		const diff = Math.floor((Date.now() - new Date(d).getTime()) / (1000 * 60 * 60 * 24));
		if (diff === 0) return 'today'; if (diff === 1) return 'yesterday';
		if (diff < 7) return `${diff}d ago`;
		return new Date(d).toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
	}
</script>

<div class="stats-page">
	<h1>Stats</h1>
	{#if loading}<p class="loading">Loading...</p>
	{:else if error}<p class="error">{error}</p>
	{:else}
		<div class="summary-row">
			<StatCard icon="🔥" value={currentStreak} label="day streak" meta={streakMeta} />
			<StatCard icon="⬆" value={level} label={levelTitle}>
				<ProgressBar value={xpPct} size="sm" />
				<span class="stat-meta">{xp} / {xpForNext} XP</span>
				<a class="xp-link" href="/how-it-works" title="100 XP/task, 50 XP/badge, 25 XP A-grade bonus. Level up every 500 XP.">How XP works →</a>
			</StatCard>
			<StatCard icon="✓" value={totalCompleted} label="completed" />
			<StatCard icon="🏆" value={`${earnedBadgeCount} / ${BADGE_CATALOG.length}`} label="earned">
				{#if newlyEarned.length > 0}<span class="new-badge">New!</span>{/if}
			</StatCard>
		</div>

		{#if totalCompleted === 0}
			<EmptyState
				icon="🎯"
				title="No tasks completed yet"
				description="Complete your first task to start tracking progress — streaks, grades, and badges await."
				ctaHref="/"
				ctaText="View your tasks"
			/>
		{:else}
			<section class="card">
				<h2>Activity</h2>
				{#if tasks.filter(t => t.status === 'completed').length === 0}
					<p class="empty">No completed tasks yet</p>
				{:else}
					<div class="heatmap">
						<div class="heatmap-labels">
							<span>Mon</span><span></span><span>Wed</span><span></span><span>Fri</span><span></span><span>Sun</span>
						</div>
						<div class="heatmap-grid">
							{#each heatmapWeeks() as week}
								<div class="heatmap-week">
									{#each week as day}
										<div class="heatmap-cell level-{day.level}" title="{day.date}: {day.label || 'no activity'}"></div>
									{/each}
								</div>
							{/each}
						</div>
					</div>
					<div class="heatmap-legend">
						<span class="legend-label">Less</span>
						<span class="legend-cell level-0"></span>
						<span class="legend-cell level-1"></span>
						<span class="legend-cell level-2"></span>
						<span class="legend-cell level-3"></span>
						<span class="legend-label">More</span>
					</div>
				{/if}
			</section>

			<section class="card">
				<h2>Grades</h2>
				{#if completedTasks.length === 0}
					<p class="empty">No graded tasks yet</p>
				{:else}
					<div class="grade-summary">
						<span class="gs-label">average</span>
						<span class="gs-value">{avgGrade.toFixed(2)}</span>
					</div>
					<div class="grade-bars">
						{#each gradeDistribution() as { grade, count, bar }}
							<div class="grade-row">
								<span class="grade-label" style="color:{gradeColor(grade)}">{grade}</span>
								<span class="bar-text">{bar}</span>
								<span class="grade-count">{count}</span>
							</div>
						{/each}
					</div>
				{/if}
			</section>

			<section class="card">
				<h2>Languages</h2>
				{#if languageBreakdown().length === 0}
					<p class="empty">No languages yet</p>
				{:else}
					<div class="lang-pills">
						{#each languageBreakdown() as { lang, count }}
							<span class="pill"><span class="pill-name">{lang}</span><span class="pill-count">{count}</span></span>
						{/each}
					</div>
				{/if}
			</section>

			<section class="card">
				<h2>Recent</h2>
				{#if recentTasks.length === 0}
					<p class="empty">No completed tasks yet</p>
				{:else}
					{#each recentTasks() as task}
						<div class="task-row">
							<a class="task-title" href="/{task.id}">{task.title}</a>
							<span class="task-date">{formatDate(task.completed_at)}</span>
							<span class="task-grade-badge" style="background:{gradeColor(task.grade)}20;color:{gradeColor(task.grade)}">{task.grade}</span>
						</div>
					{/each}
				{/if}
			</section>
		{/if}

		<div class="back-link"><a href="/">← back to dashboard</a></div>
	{/if}
</div>

<style>
	.stats-page { max-width: 800px; margin: 24px 32px; }
	@media (max-width: 767px) { .stats-page { margin: 16px; } }

	h1 { color: var(--accent-green); font-size: 1.1rem; margin: 0 0 24px; }
	h1::before { content: '$ '; }
	h2 { color: var(--accent-green); font-size: 0.85rem; margin: 0 0 12px; }
	h2::before { content: '$ '; font-weight: 400; }

	.loading, .empty, .error { font-size: 0.8rem; margin: 0; }
	.loading, .empty { color: var(--text-secondary); }
	.error { color: var(--accent-red); }

	.summary-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 24px; }

	.stat-meta { font-size: 0.65rem; color: var(--accent-blue); }
	.new-badge { display: inline-block; background: var(--accent-green); color: var(--text-inverse); font-size: 0.6rem; font-weight: 700; padding: 2px 6px; border-radius: var(--radius-default); width: fit-content; }
	.xp-link { font-size: 0.65rem; color: var(--accent-blue); text-decoration: none; }
	.xp-link:hover { text-decoration: underline; }

	.card { background: var(--bg-surface); border: 1px solid var(--border-default); border-radius: var(--radius-default); padding: 18px 20px; margin-bottom: 16px; transition: border-color var(--t-std); }
	.card:hover { border-color: var(--accent-green); }

	.heatmap { display: flex; gap: 6px; overflow-x: auto; padding-bottom: 4px; }
	.heatmap-labels { display: flex; flex-direction: column; justify-content: flex-start; gap: 2px; padding-top: 0; flex-shrink: 0; }
	.heatmap-labels span { font-size: 0.55rem; color: var(--text-secondary); line-height: 10px; height: 10px; display: flex; align-items: center; }
	.heatmap-grid { display: flex; gap: 2px; }
	.heatmap-week { display: flex; flex-direction: column; gap: 2px; }
	.heatmap-cell { width: 10px; height: 10px; border-radius: 1px; }
	.heatmap-cell.level-0 { background: var(--bg-elevated); }
	.heatmap-cell.level-1 { background: var(--heatmap-0); }
	.heatmap-cell.level-2 { background: var(--heatmap-1); }
	.heatmap-cell.level-3 { background: var(--heatmap-2); }
	.heatmap-legend { display: flex; align-items: center; gap: 4px; margin-top: 8px; justify-content: flex-end; }
	.legend-label { font-size: 0.6rem; color: var(--text-secondary); }
	.legend-cell { width: 10px; height: 10px; border-radius: 1px; display: inline-block; }
	.legend-cell.level-0 { background: var(--bg-elevated); border: 1px solid var(--surface-2); }
	.legend-cell.level-1 { background: var(--heatmap-0); }
	.legend-cell.level-2 { background: var(--heatmap-1); }
	.legend-cell.level-3 { background: var(--heatmap-2); }

	.grade-summary { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px solid var(--surface-2); }
	.gs-label { font-size: 0.75rem; color: var(--text-secondary); }
	.gs-value { font-size: 1.1rem; color: var(--text-primary); font-weight: 700; }
	.grade-bars { margin-top: 8px; }
	.grade-row { display: flex; align-items: center; gap: 8px; margin-bottom: 4px; }
	.grade-label { font-size: 0.75rem; font-weight: 600; width: 12px; flex-shrink: 0; }
	.bar-text { font-size: 0.75rem; color: var(--accent-blue); flex: 1; letter-spacing: 1px; }
	.grade-count { font-size: 0.75rem; color: var(--text-primary); width: 20px; text-align: right; flex-shrink: 0; }

	.lang-pills { display: flex; flex-wrap: wrap; gap: 8px; }
	.pill { display: inline-flex; align-items: center; gap: 6px; background: var(--bg-elevated); border: 1px solid var(--border-default); border-radius: 20px; padding: 4px 12px 4px 10px; font-size: 0.75rem; transition: border-color var(--t-std); }
	.pill:hover { border-color: var(--accent-blue); }
	.pill-name { color: var(--text-primary); }
	.pill-count { background: var(--accent-green); color: var(--text-inverse); font-size: 0.65rem; font-weight: 700; padding: 1px 6px; border-radius: 10px; }

	.task-row { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; }
	.task-row:last-child { margin-bottom: 0; }
	.task-title { flex: 1; font-size: 0.75rem; color: var(--text-primary); text-decoration: none; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; transition: color var(--t-std); min-height: 44px; display: flex; align-items: center; }
	.task-title:hover { color: var(--accent-blue); text-decoration: underline; }
	.task-date { font-size: 0.65rem; color: var(--text-secondary); flex-shrink: 0; }
	.task-grade-badge { font-size: 0.7rem; font-weight: 700; padding: 2px 8px; border-radius: 3px; flex-shrink: 0; min-width: 24px; text-align: center; }

	.back-link { margin-top: 24px; }
	.back-link a { font-size: 0.75rem; color: var(--accent-blue); text-decoration: none; display: inline-flex; align-items: center; padding: 12px 8px; margin: -12px -8px; min-height: 44px; }
	.back-link a:hover { text-decoration: underline; }

	@media (max-width: 767px) {
		.summary-row { grid-template-columns: repeat(2, 1fr); }
	}
</style>
