<script lang="ts">
	import type { Snippet } from 'svelte';

	// Terminal window chrome: traffic-light dots + path display
	let { title = 'fromai', path = '~/fromai', children }: { title?: string; path?: string; children?: Snippet } = $props();
</script>

<div class="terminal-chrome">
	<div class="terminal-titlebar">
		<div class="terminal-dots">
			<div class="dot red"></div>
			<div class="dot yellow"></div>
			<div class="dot green"></div>
		</div>
		<span class="terminal-title">{title} — {path}</span>
	</div>
	<div class="terminal-body">
		{@render children?.()}
	</div>
</div>

<style>
	.terminal-chrome {
		flex: 1;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		border-left: 1px solid var(--border-subtle);
	}

	.terminal-titlebar {
		flex-shrink: 0;
		display: flex;
		align-items: center;
		gap: var(--space-sm);
		padding: 8px 14px;
		background: var(--bg-surface);
		border-bottom: 1px solid var(--border-subtle);
	}

	.terminal-dots {
		display: flex;
		gap: 6px;
		flex-shrink: 0;
	}

	.dot {
		width: 10px;
		height: 10px;
		border-radius: 50%;
	}

	.dot.red {
		background: var(--dot-red);
	}

	.dot.yellow {
		background: var(--dot-yellow);
	}

	.dot.green {
		background: var(--dot-green);
	}

	.terminal-title {
		flex: 1;
		text-align: center;
		font-size: 0.7rem;
		color: var(--text-secondary);
		padding-right: 40px;
		font-family: var(--font-mono);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.terminal-body {
		flex: 1;
		overflow-y: auto;
	}
</style>
