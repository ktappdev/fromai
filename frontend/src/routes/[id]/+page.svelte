<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { pb } from '$lib/pocketbase.js';
	import { registerSvelteLanguage } from '$lib/monaco-svelte.js';
	import ContextModal from './ContextModal.svelte';
	let { data } = $props<{ data: { id: string } }>();

	let task = $state<any>(null);
	let loading = $state(true);
	let error = $state('');
	let editorContainer = $state<HTMLDivElement | null>(null);
	let editor: any;
	let saving = $state(false);
	let saveStatus = $state('');
	let finishing = $state(false);
	let confirmArchive = $state(false);
	let archiving = $state(false);
	let deletingPermanently = $state(false);
	let monacoReady = $state(false);
	let showContextModal = $state(false);
	let hasChanges = $state(false);

	// Derived state for read-only mode (completed tasks)
	let isReadOnly = $derived(task?.status === 'completed');

	function getMonacoLanguage(lang: string): string {
		const map: Record<string, string> = {
			typescript: 'typescript',
			javascript: 'javascript',
			python: 'python',
			go: 'go',
			rust: 'rust',
			java: 'java',
			cpp: 'cpp',
			svelte: 'svelte'
		};
		return map[lang] ?? 'plaintext';
	}

	async function loadTask(id: string) {
		loading = true;
		error = '';
		try {
			task = await pb.getTask(id);
		} catch (e: any) {
			error = e.message || 'Failed to load task';
			task = null;
		} finally {
			loading = false;
		}
	}

	// Reload task whenever the route ID changes
	$effect(() => {
		const id = data.id;
		// Reset per-task UI state when navigating to a different task
		confirmArchive = false;
		saveStatus = '';
		error = '';
		saving = false;
		finishing = false;
		archiving = false;
		deletingPermanently = false;
		if (editor) {
			editor.dispose();
			editor = null;
		}
		loadTask(id);
	});

	// Realtime subscription for this task
	$effect(() => {
		const id = data.id;
		if (!id) return;

		let unsub: (() => Promise<void>) | null = null;

		pb.subscribeToTask(id, (e: any) => {
			// Delete event from another session — redirect away from stale page
			if (e.action === 'delete') {
				goto('/');
				return;
			}
			// Archived from another session — redirect to home
			if (e.action === 'update' && e.record?.archived === true) {
				goto('/');
				return;
			}
			// Normal update/create — refresh local state
			if (e.record?.id === id) {
				task = e.record;
			}
		}).then((u) => {
			unsub = u;
		});

		return () => {
			if (unsub) unsub();
		};
	});

	// Load Monaco script once on mount
	onMount(() => {
		const script = document.createElement('script');
		script.src = 'https://cdn.jsdelivr.net/npm/monaco-editor@0.52.2/min/vs/loader.js';
		script.onload = () => {
			(window as any).require.config({
				paths: { vs: 'https://cdn.jsdelivr.net/npm/monaco-editor@0.52.2/min/vs' }
			});
			(window as any).require(['vs/editor/editor.main'], () => {
				const monaco = (window as any).monaco;
				registerSvelteLanguage(monaco);
				monacoReady = true;
			});
		};
		document.head.appendChild(script);

		return () => {
			if (editor) editor.dispose();
			script.remove();
		};
	});

	// Create or swap editor model when Monaco is ready and task changes
	$effect(() => {
		if (!monacoReady || !editorContainer || !task) return;

		const monaco = (window as any).monaco;
		const code = task.code ?? '';
		const lang = getMonacoLanguage(task.language ?? 'typescript');

		if (editor) {
			const oldModel = editor.getModel();
			if (oldModel) oldModel.dispose();
			const newModel = monaco.editor.createModel(code, lang);
			editor.setModel(newModel);
			editor.updateOptions({ readOnly: isReadOnly });
		} else {
			editor = monaco.editor.create(editorContainer, {
				value: code,
				language: lang,
				theme: 'vs-dark',
				automaticLayout: true,
				fontSize: 14,
				minimap: { enabled: false },
				scrollBeyondLastLine: false,
				readOnly: isReadOnly
			});

			// Add Ctrl/Cmd+S save binding for non-completed tasks
			if (!isReadOnly) {
				editor.addCommand(monaco.KeyMod.CtrlCmd | monaco.KeyCode.KeyS, () => {
					save();
				});

				// Track changes to enable/disable Finish button
				hasChanges = editor.getValue() !== task.starter_code;
				editor.onDidChangeModelContent(() => {
					hasChanges = editor.getValue() !== task.starter_code;
				});
			}
		}
	});

	async function save(): Promise<boolean> {
		if (!editor || !task) return false;
		saving = true;
		saveStatus = '';
		const code = editor.getValue();
		try {
			task = await pb.updateTaskCode(data.id, code);
			saveStatus = 'Saved';
			saving = false;
			setTimeout(() => (saveStatus = ''), 2000);
			return true;
		} catch (e: any) {
			saveStatus = e.message || 'Save failed';
			saving = false;
			setTimeout(() => (saveStatus = ''), 2000);
			return false;
		}
	}

	async function finish() {
		if (!editor || !task) return;
		finishing = true;
		const saved = await save();
		if (!saved) {
			finishing = false;
			return;
		}
		try {
			task = await pb.submitTask(data.id);
		} catch (e: any) {
			saveStatus = e.message || 'Finish failed';
		}
		finishing = false;
	}

	function promptArchive() {
		confirmArchive = true;
	}

	async function doArchive() {
		archiving = true;
		try {
			await pb.archiveTask(data.id);
			goto('/');
		} catch (e: any) {
			saveStatus = e.message || 'Archive failed';
			archiving = false;
		}
	}

	async function doDeletePermanently() {
		deletingPermanently = true;
		try {
			await pb.deleteTask(data.id);
			goto('/');
		} catch (e: any) {
			saveStatus = e.message || 'Delete failed';
			deletingPermanently = false;
		}
	}
</script>

<div class="task-view">
	{#if loading}
		<div class="loading">Loading task...</div>
	{:else if error}
		<div class="error">{error}</div>
	{:else if task}
		<div class="info-panel">
			<div class="info-header">
				<h2>{task.title}</h2>
				<span class="status-badge" class:completed={task.status === 'completed'}>{task.status}</span>
			</div>
			{#if task.description}
				<button class="view-context-btn" onclick={() => showContextModal = true}>
					<span class="prompt">$</span> view context
				</button>
			{/if}
			<div class="meta">
				<span>Language: <code>{task.language}</code></span>
				<span>Updated: {new Date(task.updated_at).toLocaleString()}</span>
			</div>
			{#if task.grade}
				<div class="grade">
					<strong>Grade:</strong> {task.grade}
					{#if task.feedback}
						<p>{task.feedback}</p>
					{/if}
				</div>
			{/if}
			<div class="actions">
				<button onclick={save} disabled={saving || isReadOnly}>
					{saving ? 'Saving...' : 'Save'}
				</button>
				<button class="finish" onclick={finish} disabled={finishing || task.status === 'completed' || !hasChanges}>
					{finishing ? 'Finishing...' : 'Finish'}
				</button>
				{#if saveStatus}
					<span class="save-status">{saveStatus}</span>
				{/if}
				{#if isReadOnly}
					<span class="readonly-badge">read-only</span>
				{/if}
				{#if !hasChanges && !isReadOnly}
					<span class="no-changes-hint">Make changes before finishing</span>
				{/if}
				<span class="spacer"></span>
				{#if confirmArchive}
					<button class="archive" onclick={doArchive} disabled={archiving || deletingPermanently}>
						{archiving ? 'Archiving...' : 'Archive'}
					</button>
					<button class="delete-permanent" onclick={doDeletePermanently} disabled={archiving || deletingPermanently}>
						{deletingPermanently ? 'Deleting...' : 'Delete permanently'}
					</button>
					<button class="cancel" onclick={() => confirmArchive = false} disabled={archiving || deletingPermanently}>Cancel</button>
				{:else}
					<button class="archive collapsed" onclick={promptArchive}>Archive</button>
				{/if}
			</div>
		</div>
		<div class="editor-wrapper">
			<div bind:this={editorContainer} class="monaco-container"></div>
		</div>
	{:else}
		<div class="error">Task not found</div>
	{/if}
</div>

<ContextModal open={showContextModal} onClose={() => showContextModal = false} content={task?.description ?? ''} />

<style>
	.task-view { display: flex; flex-direction: column; height: 100%; font-family: 'SF Mono', Monaco, 'Cascadia Code', 'Fira Code', 'JetBrains Mono', monospace; }
	.loading, .error { padding: 20px; color: var(--text-secondary); font-size: 0.8rem; }
	.error { color: var(--accent-red); }
	.info-panel { padding: 14px 18px; border-bottom: 1px solid var(--border-subtle); background: var(--bg-surface); flex-shrink: 0; }
	.info-header { display: flex; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 10px; }
	.info-header h2 { margin: 0; font-size: 0.9rem; color: var(--text-primary); font-weight: 600; }
	.info-header h2::before { content: '$ cat '; color: var(--accent-green); font-weight: 400; }
	.status-badge { font-size: 0.65rem; padding: 2px 8px; background: var(--border-subtle); color: var(--text-secondary); text-transform: uppercase; font-weight: 600; border-radius: 3px; letter-spacing: 0.5px; }
	.status-badge.completed { background: rgba(35, 134, 54, 0.15); color: var(--accent-green-dim); }
	.meta { display: flex; gap: 16px; font-size: 0.7rem; color: var(--text-secondary); margin-bottom: 12px; }
	.meta code { background: var(--bg-primary); padding: 1px 5px; color: var(--accent-blue); font-family: inherit; border-radius: 2px; }
	.grade { background: var(--bg-primary); border: 1px solid var(--border-subtle); padding: 8px 12px; margin-bottom: 12px; font-size: 0.8rem; border-radius: 3px; }
	.grade::before { content: '$ grade\A'; color: var(--accent-green); white-space: pre; }
	.grade p { margin: 6px 0 0; color: var(--text-secondary); white-space: pre-wrap; line-height: 1.5; }
	.actions { display: flex; align-items: center; gap: 8px; }
	.actions button { background: var(--accent-blue-pressed); color: var(--text-on-accent); border: none; padding: 6px 14px; font-size: 0.8rem; font-weight: 600; cursor: pointer; font-family: inherit; }
	.actions button:hover:not(:disabled) { background: var(--accent-blue-hover); }
	.actions button.finish { background: var(--accent-green); color: var(--text-inverse); }

	.actions button.finish:hover:not(:disabled) { background: var(--accent-green-hover); }
	.actions button:disabled { opacity: 0.4; cursor: not-allowed; }
	.actions .spacer { flex: 1; }
	.actions button.archive { background: var(--accent-green); color: var(--text-inverse); }
	.actions button.archive:hover:not(:disabled) { background: var(--accent-green-hover); }
	.actions button.archive.collapsed { background: transparent; color: var(--text-secondary); border: 1px solid var(--text-secondary); }
	.actions button.archive.collapsed:hover:not(:disabled) { color: var(--text-primary); border-color: var(--text-primary); }
	.actions button.delete-permanent { background: transparent; color: var(--accent-red); border: 1px solid var(--accent-red); }
	.actions button.delete-permanent:hover:not(:disabled) { background: rgba(248, 81, 73, 0.1); }
	.actions button.cancel { background: transparent; color: var(--text-secondary); border: none; padding: 6px 10px; }
	.actions button.cancel:hover:not(:disabled) { color: var(--text-primary); }

	.save-status { font-size: 0.75rem; color: var(--accent-green-dim); }
	.readonly-badge { font-size: 0.65rem; padding: 2px 8px; background: rgba(210, 153, 34, 0.15); color: var(--accent-amber); font-weight: 600; }
	.no-changes-hint { font-size: 0.7rem; color: var(--accent-amber); }
	.editor-wrapper { flex: 1; overflow: hidden; position: relative; border-top: 1px solid var(--border-subtle); }
	.monaco-container { position: absolute; inset: 0; }
	.view-context-btn { background: transparent; color: var(--accent-blue); border: 1px solid var(--border-subtle); padding: 4px 12px; font-size: 0.75rem; font-family: inherit; cursor: pointer; text-align: left; margin-bottom: 12px; border-radius: 3px; }
	.view-context-btn:hover { background: rgba(88, 166, 255, 0.1); border-color: var(--accent-blue); }
	.view-context-btn .prompt { color: var(--accent-green); margin-right: 6px; }

	@media (max-width: 767px) {
		.task-view {
			height: 100%;
		}

		.info-panel {
			padding: 12px 16px;
		}

		.view-context-btn {
			font-size: 16px;
			padding: 12px;
			min-height: 44px;
			width: 100%;
			box-sizing: border-box;
		}

		.actions {
			flex-wrap: wrap;
		}

		.actions button {
			font-size: 16px;
			padding: 12px 16px;
			min-height: 44px;
			flex: 1 1 calc(50% - 4px);
		}

		.actions button.archive.collapsed,
		.actions button.cancel {
			flex: 1 1 100%;
		}
	}
</style>
