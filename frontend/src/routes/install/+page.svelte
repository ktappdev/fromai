<script lang="ts">
	import CodeBlock from '$lib/components/CodeBlock.svelte';
</script>

<div class="install">
	<h1>Install fai CLI</h1>
	<p class="intro">Install the fromai CLI to manage tasks from your terminal.</p>

	<section class="method">
		<h2>Homebrew</h2>
		<p class="desc">Install via Homebrew tap (recommended for macOS/Linux).</p>
		<CodeBlock command="brew install ktappdev/tap/fai" copy copyId="brew-install" />
	</section>

	<section class="method">
		<h2>Direct Download</h2>
		<p class="desc">Download a pre-built binary for your platform.</p>
		<CodeBlock command="curl -L -o fai <RELEASE_URL>" copy copyId="download" />
		<CodeBlock command="chmod +x fai" copy copyId="chmod" />
		<CodeBlock command="sudo mv fai /usr/local/bin/" copy copyId="move" />
	</section>

	<section class="method">
		<h2>Go Install</h2>
		<p class="desc">Install directly from source using Go toolchain.</p>
		<CodeBlock command="go install github.com/kentaylor/fromai/cli/cmd/fai@latest" copy copyId="go-install" />
	</section>

	<section class="method">
		<h2>Build from Source</h2>
		<p class="desc">Clone and build manually.</p>
		<CodeBlock command="git clone https://github.com/kentaylor/fromai.git" copy copyId="clone" />
		<CodeBlock command="cd fromai/cli" copy copyId="cd-cli" />
		<CodeBlock command="go build -o fai ./cmd/fai" copy copyId="build" />
		<CodeBlock command="sudo mv fai /usr/local/bin/" copy copyId="move-build" />
	</section>

	<section class="method">
		<h2>Verify Installation</h2>
		<p class="desc">Confirm fai is installed and working.</p>
		<CodeBlock command="fai --help" copy copyId="help" />
	</section>

	<section class="method">
		<h2>Configure</h2>
		<p class="desc">Set up authentication with your API key.</p>
		<CodeBlock command="fai init --key <your-api-key> --base-url <backend-url>" copy copyId="init" />
		<p class="note">Get your API key → <a href="/settings">Settings</a></p>
		<CodeBlock command="fai whoami" copy copyId="whoami" />
		<p class="note">Verify authentication is working.</p>
	</section>
</div>

<style>
	.install {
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

	.intro {
		color: var(--text-secondary);
		font-size: 0.75rem;
		margin: 0 0 28px;
	}

	.method {
		margin-bottom: 32px;
	}

	.method:last-child {
		margin-bottom: 0;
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

	.desc {
		color: var(--text-secondary);
		font-size: 0.7rem;
		margin: 0 0 12px;
	}

	.note {
		color: var(--text-secondary);
		font-size: 0.7rem;
		margin: 10px 0 0 0;
	}

	.note a {
		color: var(--accent-green-dim);
		text-decoration: none;
	}

	.note a:hover {
		text-decoration: underline;
	}
</style>
