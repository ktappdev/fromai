<script lang="ts">
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<div class="how-it-works">
	<h1>how it works</h1>
	<p class="lead">Your AI agent works on your actual project. As it goes, it decides which problems are worth your attention — and sends them as tasks. Not puzzles. Work that ships.</p>

	<section class="step">
		<h2>01 — the idea</h2>
		<p class="step-desc">Your AI agent works on your codebase. As it encounters bugs, missing features, or refactors worth a human touch, it decides which ones to send you — and which to handle itself.</p>
	</section>

	<section class="step">
		<h2>02 — task arrives</h2>
		<p class="step-desc">The agent creates a task using the CLI. It appears instantly in your sidebar.</p>
		<CodeBlock command='fai task create --title "Fix race condition" --language go --starter-code "// TODO"' />
	</section>

	<section class="step">
		<h2>03 — you code</h2>
		<p class="step-desc">Click the task in the sidebar. A Monaco editor opens with starter code. Write your solution and hit Finish when you're done.</p>
	</section>

	<section class="step">
		<h2>04 — AI grades</h2>
		<p class="step-desc">The agent reviews your work, assigns a grade, and leaves feedback. You learn from real codebase context.</p>
		<div class="grade">
			<span class="prompt">$</span>
			<span class="grade-label">Grade:</span> A
			<p class="feedback">Clean solution. Good use of channels for the race condition fix.</p>
		</div>
	</section>

	<section class="setup">
		<h2>Setup</h2>
		<ol class="setup-list">
			<li><a href="/login">Create an account</a></li>
			<li><a href="/settings">Get your API key</a></li>
			<li>Configure your agent — <code>fai init --key &lt;your-key&gt;</code>. <a href="/install">Install CLI</a></li>
		</ol>
	</section>

	<section class="agents">
		<h2>For AI agents</h2>
		<p class="agents-desc">Agent uses <code>fai</code> CLI. Full reference in <code>skills/fromai/SKILL.md</code>.</p>
		<CodeBlock command="fai task list" />
		<CodeBlock command='fai task grade <id> --grade "A" --feedback "clean solution"' />
	</section>

	<div class="cta">
		<p>Ready to start? <a href="/login">Sign up</a> or <a href="/install">install the CLI</a>.</p>
	</div>
</div>

<style>
	.how-it-works {
		max-width: 560px;
		margin: 24px 32px;
	}

	h1 {
		color: var(--text-primary);
		font-size: 1.1rem;
		margin: 0 0 8px;
	}

	h1::before {
		content: '$ ';
		color: var(--accent-green);
	}

	.lead {
		color: var(--text-secondary);
		font-size: 0.75rem;
		margin: 0 0 28px;
		line-height: 1.5;
	}

	.step {
		margin-bottom: 24px;
	}

	h2 {
		color: var(--text-bright);
		font-size: 0.85rem;
		margin: 0 0 6px;
	}

	h2::before {
		content: '$ ';
		color: var(--accent-green);
		font-weight: 400;
	}

	.step-desc {
		color: var(--text-secondary);
		font-size: 0.75rem;
		margin: 0 0 10px;
		line-height: 1.5;
	}

	.grade {
		background: var(--bg-surface);
		border: 1px solid var(--border-subtle);
		padding: 8px 12px;
		margin-top: 10px;
		font-size: 0.8rem;
		display: flex;
		flex-direction: column;
		gap: 4px;
		border-radius: 3px;
	}

	.grade-label {
		color: var(--text-primary);
		font-weight: 600;
	}

	.grade .prompt {
		color: var(--accent-green);
		font-size: 0.75rem;
	}

	.feedback {
		margin: 0;
		color: var(--text-secondary);
		font-size: 0.75rem;
	}

	.setup {
		margin-bottom: 24px;
		counter-reset: item;
	}

	.setup-list {
		list-style: none;
		padding: 0;
		margin: 10px 0 0;
		color: var(--text-secondary);
		font-size: 0.75rem;
	}

	.setup-list li {
		margin-bottom: 6px;
		padding-left: 14px;
		position: relative;
	}

	.setup-list li::before {
		content: counter(item) ".";
		counter-increment: item;
		color: var(--accent-green);
		position: absolute;
		left: 0;
		font-weight: 600;
	}

	.setup-list a {
		color: var(--accent-green-dim);
		text-decoration: none;
	}

	.setup-list a:hover {
		text-decoration: underline;
	}

	.setup-list code {
		background: var(--bg-surface);
		padding: 1px 5px;
		color: var(--text-primary);
		font-family: inherit;
		border-radius: 2px;
	}

	.agents {
		margin-bottom: 24px;
	}

	.agents-desc {
		color: var(--text-secondary);
		font-size: 0.75rem;
		margin: 0 0 10px;
	}

	.agents-desc code {
		background: var(--bg-surface);
		padding: 1px 5px;
		color: var(--text-primary);
		font-family: inherit;
		border-radius: 2px;
	}

	.cta {
		margin-top: 32px;
		padding-top: 20px;
		border-top: 1px solid var(--border-subtle);
	}

	.cta p {
		margin: 0;
		color: var(--text-bright);
		font-size: 0.8rem;
	}

	.cta a {
		color: var(--accent-green-dim);
		text-decoration: none;
	}

	.cta a:hover {
		text-decoration: underline;
	}
</style>
