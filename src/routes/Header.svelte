<script lang="ts">
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
</script>

<header class="sticky top-0 z-20 border-b border-violet-400/20 bg-[#0b0a14]/85 backdrop-blur-xl">
	<div class="mx-auto flex h-16 max-w-5xl items-center justify-between px-6">
		<a href={resolve('/')} class="flex items-center gap-2.5 text-sm font-semibold tracking-tight text-white no-underline">
			<span class="inline-flex h-7 w-7 items-center justify-center rounded-lg bg-violet-400 font-mono text-xs font-bold text-[#0b0a14]">
				RK
			</span>
			RakitKode Academy
		</a>
		<nav class="flex items-center gap-2 text-xs font-semibold">
			<a
				href={resolve('/')}
				class={[
					'rounded-full px-3.5 py-1.5 transition no-underline',
					page.url.pathname === '/' ? 'bg-violet-400 text-[#0b0a14]' : 'text-violet-200 hover:text-white'
				]}
			>
				Bootcamp
			</a>
			<a
				href={resolve('/about')}
				class={[
					'rounded-full px-3.5 py-1.5 transition no-underline',
					page.url.pathname === '/about' ? 'bg-violet-400 text-[#0b0a14]' : 'text-violet-200 hover:text-white'
				]}
			>
				Metodologi (/about)
			</a>
		</nav>
	</div>
</header>
