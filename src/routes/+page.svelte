<script lang="ts">
	import { onMount } from 'svelte';
	import gsap from 'gsap';
	import { animate } from 'motion';

	const TRACKS = {
		'Fullstack TypeScript': { weeks: 14, projects: 5, salary: 'Rp 14–22 jt', stack: 'Next.js · Node · PostgreSQL' },
		'Cloud & DevOps': { weeks: 12, projects: 4, salary: 'Rp 16–26 jt', stack: 'Docker · Linux · CI/CD · Caddy' },
		'AI Engineering': { weeks: 12, projects: 4, salary: 'Rp 18–28 jt', stack: 'Python · RAG · Evaluation' }
	} as const;

	type TrackKey = keyof typeof TRACKS;
	let selected = $state<TrackKey>('Fullstack TypeScript');
	let cardEl: HTMLElement | undefined = $state();
	let rootEl: HTMLElement | undefined = $state();

	const spec = $derived(TRACKS[selected]);

	function selectTrack(track: TrackKey) {
		selected = track;
		if (cardEl) animate(cardEl, { scale: [0.97, 1] }, { duration: 0.25 });
	}

	onMount(() => {
		if (!rootEl) return;
		const ctx = gsap.context(() => {
			gsap.fromTo('.rk-stagger', { y: 22, opacity: 0 }, { y: 0, opacity: 1, duration: 0.7, stagger: 0.08, ease: 'power3.out' });
			gsap.utils.toArray<SVGPathElement>('.rk-draw').forEach((path) => {
				const len = path.getTotalLength();
				gsap.fromTo(path, { strokeDasharray: len, strokeDashoffset: len }, { strokeDashoffset: 0, duration: 1.5, ease: 'power2.out' });
			});
		}, rootEl);
		return () => ctx.revert();
	});
</script>

<svelte:head>
	<title>RakitKode Academy — Bootcamp Fullstack &amp; Cloud Engineering</title>
	<meta name="description" content="Bootcamp pemrograman intensif berbasis proyek produksi." />
</svelte:head>

<div bind:this={rootEl} class="space-y-12">
	<section class="grid items-center gap-10 lg:grid-cols-[1.1fr_0.9fr]">
		<div>
			<span class="rk-stagger inline-block rounded-full border border-violet-400/30 bg-violet-400/10 px-3.5 py-1 font-mono text-[11px] tracking-widest text-violet-300 uppercase">
				SvelteKit + Adapter Static · EdTech Platform
			</span>
			<h1 class="rk-stagger mt-4 text-4xl font-semibold tracking-tight text-white sm:text-5xl">
				Dari baris kode pertama ke <span class="text-violet-400">produksi nyata.</span>
			</h1>
			<p class="rk-stagger mt-4 text-base leading-relaxed text-violet-200/80">
				Kurikulum intensif dengan code review engineer senior, lab deployment langsung, dan simulasi insiden server nyata.
			</p>
		</div>

		<div class="rk-stagger rounded-2xl border border-violet-400/25 bg-[#131122] p-6">
			<div class="flex justify-between font-mono text-[11px] text-violet-300/75">
				<span>LEARNING PROGRESSION GRAPH</span>
				<span class="text-rose-400">BATCH #18 BUKA</span>
			</div>
			<svg viewBox="0 0 380 165" class="mt-3 w-full" aria-label="Kurva progres belajar RakitKode">
				<path class="rk-draw" d="M 25 135 C 95 135, 115 80, 190 80 C 265 80, 290 28, 355 28" fill="none" stroke="rgba(167,139,250,0.45)" stroke-width="2" />
				<path class="roadmap-trace" d="M 25 135 C 95 135, 115 80, 190 80 C 265 80, 290 28, 355 28" fill="none" stroke="#fb7185" stroke-width="3" stroke-linecap="round" />
				<circle cx="25" cy="135" r="6" fill="#a78bfa" />
				<circle cx="190" cy="80" r="6" fill="#fb7185" />
				<circle cx="355" cy="28" r="6" fill="#34d399" />
				<text x="15" y="155" font-size="10" fill="#ddd6fe" font-family="monospace">Dasar</text>
				<text x="155" y="102" font-size="10" fill="#ddd6fe" font-family="monospace">Production Lab</text>
				<text x="295" y="18" font-size="10" fill="#6ee7b7" font-family="monospace">Hired</text>
			</svg>
		</div>
	</section>

	<section class="rk-stagger rounded-2xl border border-violet-400/25 bg-[#131122] p-7">
		<p class="font-mono text-xs tracking-widest text-violet-300 uppercase">PILIH JALUR KARIR</p>
		<div class="mt-4 flex flex-wrap gap-2.5">
			{#each Object.keys(TRACKS) as track}
				<button
					type="button"
					onclick={() => selectTrack(track as TrackKey)}
					class={[
						'cursor-pointer rounded-xl border px-4 py-2 text-sm font-semibold transition',
						selected === track
							? 'border-violet-400 bg-violet-400 text-[#0b0a14]'
							: 'border-violet-400/25 bg-white/5 text-violet-100 hover:border-violet-400'
					]}
				>
					{track}
				</button>
			{/each}
		</div>

		<div bind:this={cardEl} class="mt-6 grid gap-4 rounded-xl border border-white/10 bg-[#0b0a14] p-5 sm:grid-cols-3">
			<div>
				<span class="font-mono text-xs text-violet-300/75">DURASI &amp; PROYEK</span>
				<p class="mt-1 font-mono text-xl font-bold text-white">{spec.weeks} Minggu · {spec.projects} App</p>
			</div>
			<div>
				<span class="font-mono text-xs text-violet-300/75">MEDIAN GAJI LULUSAN</span>
				<p class="mt-1 font-mono text-xl font-bold text-rose-400">{spec.salary}</p>
			</div>
			<div>
				<span class="font-mono text-xs text-violet-300/75">CORE STACK</span>
				<p class="mt-1 font-mono text-sm text-emerald-300">{spec.stack}</p>
			</div>
		</div>
	</section>
</div>
