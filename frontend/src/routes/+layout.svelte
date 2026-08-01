<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import { pb } from '$lib/pocketbase.js';
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import { afterNavigate } from '$app/navigation';
	import BadgeToast from '$lib/components/BadgeToast.svelte';
	import LevelToast from '$lib/components/LevelToast.svelte';
	import TerminalHeader from '$lib/components/TerminalHeader.svelte';
	import { getBadgeDef, type BadgeDef } from '$lib/gamification.js';
	import '../app.css';

	let { children } = $props();

	// Mobile sidebar state
	let sidebarOpen = $state(false);

	let user = $state<any>(null);
	let tasks = $state<any[]>([]);
	let loading = $state(true);

	// Toast state
	let toastQueue = $state<BadgeDef[]>([]);
	let currentToast = $state<BadgeDef | null>(null);
	let baselineBadgeIds = $state<Set<string>>(new Set());
	let userStatsId = $state<string | null>(null);
	// Level toast state
	let levelToast = $state<{ visible: boolean; newLevel: number }>({ visible: false, newLevel: 1 });
	let previousLevel = $state<number | null>(null);

	async function loadData() {
		try {
			// Skip authRefresh call if no token exists
			if (!pb.getAuthToken()) {
				user = null;
				tasks = [];
				return;
			}
			user = await pb.getMe();
			if (user) {
				tasks = await pb.listTasks();
			} else {
				// Clear tasks if user is null (truly unauthenticated)
				tasks = [];
			}
		} catch (e) {
			console.error('Failed to load data', e);
		} finally {
			loading = false;
		}
	}

	onMount(() => {
		loadData();
	});

	afterNavigate(() => {
		// Reload user data after navigation from login/signup
		loadData();
	});

	// Realtime subscription for tasks
	$effect(() => {
		if (!user) return;

		let unsub: (() => Promise<void>) | null = null;

		pb.subscribeToTasks((e: any) => {
			if (e.action === 'create') {
				tasks = [e.record, ...tasks];
			} else if (e.action === 'update') {
				if (e.record.archived === true) {
					tasks = tasks.filter((t) => t.id !== e.record.id);
				} else {
					tasks = tasks.map((t) => (t.id === e.record.id ? e.record : t));
				}
			} else if (e.action === 'delete') {
				tasks = tasks.filter((t) => t.id !== e.record.id);
			}
		}).then((u) => {
			unsub = u;
		});

		return () => {
			if (unsub) unsub();
		};
	});

	// Load stats and subscribe to badge updates
	$effect(() => {
		if (!user) return;

		let unsub: (() => Promise<void>) | null = null;
		let subPromise: Promise<(() => Promise<void>)> | null = null;

		pb.getMyStats()
			.then((stats: any) => {
				if (stats && stats.id) {
					userStatsId = stats.id;
					// Store initial badge IDs as baseline
					if (stats.badges && Array.isArray(stats.badges)) {
						baselineBadgeIds = new Set(stats.badges);
					}
					// Store initial level as baseline
					if (stats.level && previousLevel === null) {
						previousLevel = stats.level;
					}

					// Subscribe to user_stats for real-time badge updates
					subPromise = pb.subscribeToUserStats(stats.id, (updatedStats: any) => {
						if (updatedStats.badges && Array.isArray(updatedStats.badges)) {
							const newBadges = updatedStats.badges.filter(
								(id: string) => !baselineBadgeIds.has(id)
							);
							if (newBadges.length > 0) {
								// Add new badges to toast queue
								newBadges.forEach((badgeId: string) => {
									const def = getBadgeDef(badgeId);
									if (def) {
										toastQueue = [...toastQueue, def];
									}
								});
								// Update baseline
								baselineBadgeIds = new Set(updatedStats.badges);
							}
						}
						// Level up detection: only fire if we're not on the onboarding page
						if (
							updatedStats.level &&
							previousLevel !== null &&
							updatedStats.level > previousLevel &&
							$page.url.pathname !== '/onboarding'
						) {
							levelToast = { visible: true, newLevel: updatedStats.level };
							previousLevel = updatedStats.level;
						} else if (updatedStats.level) {
							previousLevel = updatedStats.level;
						}
					});
					subPromise.then((u) => {
						unsub = u;
					});
				}
			})
			.catch((err) => {
				console.error('Failed to load stats:', err);
			});

		return () => {
			if (subPromise) {
				subPromise.then((u) => u?.());
			} else if (unsub) {
				unsub();
			}
		};
	});

	// Toast queue cycling
	$effect(() => {
		if (toastQueue.length > 0 && !currentToast) {
			currentToast = toastQueue[0];
			toastQueue = toastQueue.slice(1);
		}
	});

	function handleToastDismiss() {
		currentToast = null;
	}

	function handleLevelToastDismiss() {
		levelToast = { visible: false, newLevel: levelToast.newLevel };
	}

	function toggleSidebar() {
		sidebarOpen = !sidebarOpen;
	}

	function closeSidebar() {
		sidebarOpen = false;
	}

	// Close sidebar on Escape key
	$effect(() => {
		function handleKeyDown(e: KeyboardEvent) {
			if (e.key === 'Escape') {
				closeSidebar();
			}
		}
		window.addEventListener('keydown', handleKeyDown);
		return () => window.removeEventListener('keydown', handleKeyDown);
	});

	function getInitials(u: any): string {
		if (u.name) {
			return u.name.split(' ').map((n: string) => n[0]).join('').slice(0, 2).toUpperCase();
		}
		if (u.email) {
			return u.email.slice(0, 2).toUpperCase();
		}
		return 'U';
	}

	function formatTime(ts: number): string {
		const now = Date.now();
		const diff = now - ts;
		const seconds = diff / 1000;
		const minutes = seconds / 60;
		const hours = minutes / 60;
		const days = hours / 24;

		if (hours < 1) return 'just now';
		if (hours < 24) return `${Math.floor(hours)}h ago`;
		if (days < 7) return `${Math.floor(days)}d ago`;
		if (days < 30) return `${Math.floor(days)}d ago`;

		const date = new Date(ts);
		const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
		return `${months[date.getMonth()]} ${date.getDate()}`;
	}

	async function logout() {
		try {
			pb.signOut();
			window.location.href = '/login';
		} catch (e) {
			console.error('Logout failed', e);
		}
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>fromai</title>
	<meta name="viewport" content="width=device-width, initial-scale=1.0" />
</svelte:head>

<div class="app">
	<!-- Mobile Header -->
	<header class="mobile-header">
		<button class="hamburger" onclick={toggleSidebar} aria-label="Toggle menu">
			<span></span>
			<span></span>
			<span></span>
		</button>
		<a href="/" class="mobile-logo">
			<span class="mobile-logo-icon">$</span>
			<span class="mobile-logo-text">fromai</span>
		</a>
		{#if user}
			<a href="/settings" class="mobile-avatar" aria-label="Settings">
				{getInitials(user)}
			</a>
		{/if}
	</header>

	<!-- Mobile Sidebar Backdrop -->
	{#if sidebarOpen}
		<div
			class="sidebar-backdrop"
			role="button"
			tabindex="0"
			aria-label="Close sidebar"
			onclick={closeSidebar}
			onkeydown={(e) => (e.key === 'Enter' || e.key === ' ') && closeSidebar()}
		></div>
	{/if}

	<aside class="sidebar" class:open={sidebarOpen}>
		<div class="sidebar-header">
			<a href="/" class="logo">
				<span class="logo-icon">$</span>
				<span class="logo-text">fromai</span>
			</a>
		</div>

		{#if loading}
			<div class="loading">
				<div class="spinner"></div>
				<span>Loading...</span>
			</div>
		{:else if !user}
			<div class="auth-section">
				<p class="auth-title">Ready to code?</p>
				<p class="auth-sub">Sign in to view your assigned tasks.</p>
				<a href="/login" class="btn-primary">Sign In</a>
			</div>

			<div class="sidebar-footer">
				<a href="/how-it-works" class="settings-link">
					<span class="settings-icon">?</span>
					How It Works
				</a>
				<a href="/install" class="settings-link">
					<span class="settings-icon">⬇</span>
					Install CLI
				</a>
			</div>
		{:else}
			<div class="user-section">
				<div class="user-row">
					<div class="avatar">{getInitials(user)}</div>
					<div class="user-meta">
						<span class="user-name">{user.name || user.email?.split('@')[0] || 'User'}</span>
						<span class="user-email">{user.email}</span>
					</div>
				</div>
				<button class="logout-btn" onclick={logout} title="Log out">
					<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
				</button>
			</div>

			<div class="nav-section">
				<div class="nav-header">
					<span class="nav-label">Your Tasks</span>
					<a href="/new" class="new-link">+ New</a>
				</div>
				{#if tasks.length === 0}
					<div class="empty-state">
						<p>No tasks yet.</p>
						<span>Tasks will appear here when assigned.</span>
					</div>
				{:else}
					<ul class="task-list">
						{#each tasks as task}
							<li class:active={$page.params.id === task.id}>
								<a href="/{task.id}">
									<div class="task-info">
										<span class="task-title">{task.title}</span>
										<span class="task-time">{formatTime(task.created_at)}</span>
										<span class="task-lang">{task.language}</span>
									</div>
									<span class="task-status" class:completed={task.status === 'completed'}></span>
								</a>
							</li>
						{/each}
					</ul>
				{/if}
			</div>

			<div class="sidebar-footer">
				<a href="/how-it-works" class="settings-link">
					<span class="settings-icon">?</span>
					How It Works
				</a>
				<a href="/install" class="settings-link">
					<span class="settings-icon">⬇</span>
					Install CLI
				</a>
				<a href="/stats" class="settings-link">
					<span class="settings-icon">∑</span>
					Stats
				</a>
				<a href="/badges" class="settings-link">
					<span class="settings-icon">🏆</span>
					Badges
				</a>
				<a href="/settings" class="settings-link">
					<span class="settings-icon">⚙</span>
					Settings
				</a>
			</div>
		{/if}
	</aside>
	<main>
		<TerminalHeader title="fromai" path={$page.url.pathname || '~'}>
			{@render children()}
		</TerminalHeader>
	</main>

	{#if currentToast}
		<BadgeToast badge={currentToast} visible={true} onDismiss={handleToastDismiss} />
	{/if}

	{#if levelToast.visible}
		<LevelToast newLevel={levelToast.newLevel} visible={true} onDismiss={handleLevelToastDismiss} />
	{/if}

	<!-- Mobile Bottom Nav -->
	<nav class="mobile-nav">
		<a href="/" class:active={$page.url.pathname === '/'}>
			<span class="nav-icon">📋</span>
			<span class="nav-label">Tasks</span>
		</a>
		<a href="/new" class:active={$page.url.pathname === '/new'}>
			<span class="nav-icon">+</span>
			<span class="nav-label">New</span>
		</a>
		<a href="/stats" class:active={$page.url.pathname === '/stats'}>
			<span class="nav-icon">📊</span>
			<span class="nav-label">Stats</span>
		</a>
		<a href="/settings" class:active={$page.url.pathname === '/settings'}>
			<span class="nav-icon">⚙</span>
			<span class="nav-label">Settings</span>
		</a>
	</nav>
</div>

<style>
	.app {
		display: flex;
		height: 100dvh;
		overflow: hidden;
	}

	/* Mobile Header */
	.mobile-header {
		display: none;
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		height: 48px;
		background: var(--bg-primary);
		border-bottom: 1px solid var(--border-subtle);
		z-index: 50;
		align-items: center;
		padding: 0 12px;
		gap: 12px;
	}

	.hamburger {
		width: 44px;
		height: 44px;
		background: transparent;
		border: none;
		cursor: pointer;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 4px;
		padding: 0;
		flex-shrink: 0;
	}

	.hamburger span {
		display: block;
		width: 18px;
		height: 2px;
		background: var(--text-bright);
		transition: background var(--t-std);
	}

	.hamburger:hover span {
		background: var(--text-primary);
	}

	.mobile-logo {
		display: flex;
		align-items: center;
		gap: 6px;
		text-decoration: none;
		flex: 1;
	}

	.mobile-logo-icon {
		color: var(--accent-green);
		font-weight: 700;
		font-size: 0.9rem;
	}

	.mobile-logo-text {
		color: var(--text-primary);
		font-weight: 700;
		font-size: 0.9rem;
		letter-spacing: -0.3px;
	}

	.mobile-avatar {
		width: 28px;
		height: 28px;
		background: var(--accent-green);
		color: var(--text-inverse);
		font-size: 0.65rem;
		font-weight: 700;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 50%;
		text-decoration: none;
		flex-shrink: 0;
	}

	/* Sidebar Backdrop */
	.sidebar-backdrop {
		display: none;
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.6);
		z-index: 55;
	}

	/* ── Sidebar ── */
	.sidebar {
		width: 260px;
		background: var(--bg-primary);
		border-right: 1px solid var(--border-subtle);
		display: flex;
		flex-direction: column;
		overflow-y: auto;
	}

	/* Header */
	.sidebar-header {
		padding: 16px 18px 12px;
	}

	.logo {
		display: inline-flex;
		align-items: center;
		gap: 6px;
		text-decoration: none;
		font-weight: 700;
		font-size: 0.9rem;
		letter-spacing: -0.3px;
	}

	.logo-icon {
		color: var(--accent-green);
	}

	.logo-text {
		color: var(--text-primary);
	}

	/* Loading */
	.loading {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 20px;
		color: var(--text-secondary);
		font-size: 0.8rem;
	}

	.spinner {
		width: 12px;
		height: 12px;
		border: 2px solid var(--border-subtle);
		border-top-color: var(--accent-green-dim);
		border-radius: 50%;
		animation: spin 0.8s linear infinite;
	}

	/* Auth section */
	.auth-section {
		padding: 20px;
		margin-top: 8px;
	}

	.auth-section::before {
		content: '$ ';
		color: var(--accent-green);
	}

	.auth-title {
		margin: 0 0 6px;
		font-size: 0.9rem;
		color: var(--text-primary);
		font-weight: 600;
	}

	.auth-sub {
		margin: 0 0 18px;
		font-size: 0.75rem;
		color: var(--text-secondary);
		line-height: 1.5;
	}

	.btn-primary {
		display: inline-block;
		background: var(--accent-green);
		color: var(--text-inverse);
		text-decoration: none;
		padding: 6px 16px;
		font-size: 0.8rem;
		font-weight: 600;
		border-radius: var(--radius-default);
		border: 1px solid var(--accent-green);
		transition: background var(--t-std);
	}

	.btn-primary:hover {
		background: var(--accent-green-hover);
	}

	/* User section */
	.user-section {
		padding: 10px 14px;
		margin: 0 10px 10px;
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 10px;
		border-radius: var(--radius-default);
	}

	.user-row {
		display: flex;
		align-items: center;
		gap: 10px;
		min-width: 0;
		flex: 1;
	}

	.avatar {
		width: 28px;
		height: 28px;
		background: var(--accent-green);
		color: var(--text-inverse);
		font-size: 0.65rem;
		font-weight: 700;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
		border-radius: 50%;
	}

	.user-meta {
		display: flex;
		flex-direction: column;
		min-width: 0;
	}

	.user-name {
		font-size: 0.75rem;
		font-weight: 600;
		color: var(--text-primary);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.user-email {
		font-size: 0.65rem;
		color: var(--text-secondary);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.logout-btn {
		background: transparent;
		border: none;
		color: var(--text-secondary);
		padding: 2px;
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
		transition: color var(--t-std);
	}

	.logout-btn:hover {
		color: var(--accent-red-bg);
	}

	/* Nav section */
	.nav-section {
		flex: 1;
		overflow-y: auto;
		padding: 0 10px 16px;
	}

	.nav-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0 6px 8px;
		margin-bottom: 4px;
	}

	.nav-label {
		font-size: 0.7rem;
		color: var(--text-muted);
	}

	.nav-label::before {
		content: '$ ';
		color: var(--accent-green);
	}

	.new-link {
		color: var(--accent-green-dim);
		text-decoration: none;
		font-size: 0.75rem;
		font-weight: 600;
		padding: 2px 6px;
		transition: background var(--t-std);
	}

	.new-link:hover {
		background: rgba(35, 134, 54, 0.12);
	}

	/* Empty state */
	.empty-state {
		padding: 24px 12px;
		color: var(--text-secondary);
	}

	.empty-state::before {
		content: '$ ';
		color: var(--accent-green);
	}

	.empty-state p {
		margin: 0 0 4px;
		font-size: 0.8rem;
		color: var(--text-bright);
		display: inline;
	}

	.empty-state span {
		font-size: 0.7rem;
		color: var(--text-muted);
	}

	/* Task list */
	.task-list {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 1px;
	}

	.task-list li a {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 10px;
		padding: 8px 10px;
		color: var(--text-bright);
		text-decoration: none;
		transition: background var(--t-fast);
		position: relative;
	}

	.task-list li a::before {
		content: '> ';
		color: var(--text-muted);
		font-size: 0.7rem;
		flex-shrink: 0;
	}

	.task-list li a:hover {
		background: rgba(48, 54, 61, 0.3);
	}

	.task-list li a:hover::before {
		color: var(--accent-green-dim);
	}

	.task-list li.active a {
		background: rgba(35, 134, 54, 0.1);
		color: var(--accent-green-dim);
	}

	.task-list li.active a::before {
		content: '> ';
		color: var(--accent-green);
	}

	.task-info {
		display: flex;
		flex-direction: column;
		gap: 1px;
		min-width: 0;
		flex: 1;
	}

	.task-title {
		font-size: 0.75rem;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.task-time {
		font-size: 0.65rem;
		color: var(--text-muted);
	}

	.task-lang {
		font-size: 0.6rem;
		color: var(--text-muted);
		text-transform: lowercase;
	}

	.task-status {
		width: 6px;
		height: 6px;
		background: var(--accent-amber);
		flex-shrink: 0;
		border-radius: 1px;
	}

	.task-status.completed {
		background: var(--accent-green);
	}

	/* ── Terminal Main Window ── */
	main {
		flex: 1;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		background: var(--bg-primary);
	}

	/* Sidebar footer */
	.sidebar-footer {
		margin-top: auto;
		padding: 10px 6px 6px;
		border-top: 1px solid var(--border-subtle);
	}

	.settings-link {
		display: flex;
		align-items: center;
		gap: 8px;
		padding: 6px 10px;
		color: var(--text-secondary);
		text-decoration: none;
		font-size: 0.7rem;
		transition: color var(--t-fast);
	}

	.settings-link:hover {
		color: var(--text-bright);
	}

	.settings-icon {
		font-size: 0.8rem;
	}

	/* Mobile Bottom Nav */
	.mobile-nav {
		display: none;
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		height: 56px;
		background: var(--bg-primary);
		border-top: 1px solid var(--border-subtle);
		z-index: 50;
		justify-content: space-around;
		align-items: center;
		padding: 0 8px;
	}

	.mobile-nav a {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 2px;
		color: var(--text-secondary);
		text-decoration: none;
		min-width: 44px;
		height: 44px;
		padding: 4px 8px;
		border-top: 2px solid transparent;
		transition: color var(--t-std);
	}

	.mobile-nav a:hover {
		color: var(--text-bright);
	}

	.mobile-nav a.active {
		color: var(--accent-green);
		border-top-color: var(--accent-green);
	}

	.nav-icon {
		font-size: 1.1rem;
		line-height: 1;
	}

	.nav-label {
		font-size: 0.65rem;
		line-height: 1;
	}

	/* Mobile Responsive (< 768px) */
	@media (max-width: 767px) {
		.mobile-header {
			display: flex;
		}

		.sidebar-backdrop {
			display: block;
		}

		.sidebar {
			position: fixed;
			top: 0;
			left: 0;
			width: 280px;
			max-width: 85vw;
			height: 100dvh;
			z-index: 60;
			transform: translateX(-100%);
			transition: transform 0.2s ease;
		}

		.sidebar.open {
			transform: translateX(0);
		}

		.mobile-nav {
			display: flex;
		}

		main {
			padding-top: 48px;
			padding-bottom: 56px;
		}
	}
</style>
