<script lang="ts">
	import type { LayoutProps } from './$types';
	import Header from './Header.svelte';
	import './layout.css';

	let { children }: LayoutProps = $props();
</script>

<div class="flex min-h-screen flex-col">
	<Header />
	<main class="mx-auto w-full max-w-5xl flex-1 px-6 py-12">
		{@render children()}
	</main>
	<footer class="border-t border-violet-400/15 py-6 text-center font-mono text-xs text-violet-300/70">
		RakitKode Academy · SvelteKit 3 + Adapter Static
	</footer>
</div>
