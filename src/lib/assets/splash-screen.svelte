<script lang="ts">
	import { onMount } from 'svelte';

	let { duration = 3000, onLoadComplete }: { duration?: number; onLoadComplete: () => void } =
		$props();

	let progress = $state<number>(100);
	let isComplete = $state<boolean>(false);
	let dots = $state<number>(0);

	onMount(() => {
		const startTime = Date.now();
		const animate = () => {
			const elapsed = Date.now() - startTime;
			progress = Math.max(0, 100 - (elapsed / duration) * 100);

			if (progress > 0) {
				requestAnimationFrame(animate);
			} else {
				isComplete = true;
				setTimeout(onLoadComplete, 500);
			}
		};
		requestAnimationFrame(animate);

		const dotsInterval = setInterval(() => {
			dots = (dots + 1) % 4;
		}, 500);

		return () => clearInterval(dotsInterval);
	});
</script>

<div
	id="splash"
	data-splash-skip="%splash-skip%"
	class="fixed inset-0 z-50 flex items-center justify-center bg-[#061222] transition-opacity duration-500 {isComplete
		? 'pointer-events-none opacity-0'
		: 'opacity-100'}"
>
	<!-- Bubble tracks -->
	<div class="absolute flex h-4 w-full max-w-2xl -translate-x-16 items-center justify-center">
		<div
			class="relative flex h-4 items-center justify-end gap-3"
			style="width: {progress}%; margin-left: auto;"
		>
			{#each Array.from({ length: Math.floor(progress / 8) }, (_, i) => `pellet-${i}`) as key (key)}
				<div
					class="h-3 w-3 animate-pulse rounded-full bg-[#ffd700]"
					style="animation-delay: {Number(key.split('-')[1]) * 0.1}s;"
				></div>
			{/each}
		</div>
	</div>

	<!-- Ghost container -->
	<div
		id="ghost"
		class="absolute transition-all duration-100"
		style="left: calc({100 - progress}% - 70px); top: 50%; transform: translateY(-50%);"
	>
		<div class="animate-float">
			<div id="red">
				<div class="pupil left"></div>
				<div class="pupil right"></div>
				<div class="eye left"></div>
				<div class="eye right"></div>

				<div class="pixel" style="grid-area: top0"></div>
				<div class="pixel" style="grid-area: top1"></div>
				<div class="pixel" style="grid-area: top2"></div>
				<div class="pixel" style="grid-area: top3"></div>
				<div class="pixel" style="grid-area: top4"></div>

				<div class="pixel" style="grid-area: st0"></div>
				<div class="pixel" style="grid-area: st1"></div>
				<div class="pixel" style="grid-area: st2"></div>
				<div class="pixel" style="grid-area: st3"></div>
				<div class="pixel" style="grid-area: st4"></div>
				<div class="pixel" style="grid-area: st5"></div>

				<div class="pixel f0" style="grid-area: an1"></div>
				<div class="pixel f1" style="grid-area: an2"></div>
				<div class="pixel f1" style="grid-area: an3"></div>
				<div class="pixel f1" style="grid-area: an4"></div>
				<div class="pixel f0" style="grid-area: an6"></div>
				<div class="pixel f0" style="grid-area: an7"></div>
				<div class="pixel f0" style="grid-area: an8"></div>
				<div class="pixel f1" style="grid-area: an9"></div>
				<div class="pixel f1" style="grid-area: an10"></div>
				<div class="pixel f0" style="grid-area: an11"></div>
				<div class="pixel f0" style="grid-area: an12"></div>
				<div class="pixel f0" style="grid-area: an13"></div>
				<div class="pixel f1" style="grid-area: an15"></div>
				<div class="pixel f1" style="grid-area: an16"></div>
				<div class="pixel f1" style="grid-area: an17"></div>
				<div class="pixel f0" style="grid-area: an18"></div>
			</div>

			<!-- Shadow -->
			<div
				class="animate-shadow absolute -bottom-4 left-1/2 h-8 w-24 -translate-x-1/2 rounded-full bg-black/30 blur-lg"
			></div>
		</div>
	</div>

	<!-- Loading text -->
	<div class="absolute bottom-16 text-center">
		<p class="animate-pulse font-mono text-lg tracking-wider text-white">
			Loading{'.'.repeat(dots)}
		</p>
		<p class="mt-2 font-mono text-sm text-white/60">
			{Math.floor(100 - progress)}%
		</p>
	</div>
</div>

<style>
	#ghost {
		scale: 0.8;
	}

	#red {
		width: 140px;
		height: 140px;
		display: grid;
		animation: upNDown 0.5s infinite;
		grid-template-columns: repeat(14, 1fr);
		grid-template-rows: repeat(14, 1fr);
		grid-template-areas:
			'a1 a2 a3 a4 a5 top0 top0 top0 top0 a10 a11 a12 a13 a14'
			'b1 b2 b3 top1 top1 top1 top1 top1 top1 top1 top1 b12 b13 b14'
			'c1 c2 top2 top2 top2 top2 top2 top2 top2 top2 top2 top2 c13 c14'
			'd1 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 d14'
			'e1 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 e14'
			'f1 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 top3 f14'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4 top4'
			'st0 st0 an4 st1 an7 st2 an10 an10 st3 an13 st4 an16 st5 st5'
			'an1 an2 an3 an5 an6 an8 an9 an9 an11 an12 an14 an15 an17 an18';
	}

	.pixel {
		background: red;
	}

	.f0 {
		animation: flicker0 0.5s infinite;
	}
	.f1 {
		animation: flicker1 0.5s infinite;
	}

	@keyframes flicker0 {
		0%,
		49% {
			background: red;
		}
		50%,
		100% {
			background: transparent;
		}
	}
	@keyframes flicker1 {
		0%,
		49% {
			background: transparent;
		}
		50%,
		100% {
			background: red;
		}
	}

	@keyframes upNDown {
		0%,
		49% {
			transform: translateY(0);
		}
		50%,
		100% {
			transform: translateY(-10px);
		}
	}

	.animate-float {
		animation: upNDown 0.5s infinite;
	}

	.eye {
		width: 40px;
		height: 50px;
		position: absolute;
		top: 30px;
	}
	.eye::before {
		content: '';
		background: white;
		width: 20px;
		height: 50px;
		position: absolute;
		left: 10px;
	}
	.eye::after {
		content: '';
		background: white;
		width: 40px;
		height: 30px;
		position: absolute;
		top: 10px;
	}
	.eye.left {
		left: 10px;
	}
	.eye.right {
		right: 30px;
	}

	.pupil {
		width: 20px;
		height: 20px;
		background: #061222;
		position: absolute;
		top: 50px;
		animation: eyes 3s infinite;
		z-index: 1;
	}
	.pupil.left {
		left: 10px;
	}
	.pupil.right {
		right: 50px;
	}

	@keyframes eyes {
		0%,
		49% {
			transform: translateX(0);
		}
		50%,
		99% {
			transform: translateX(10px);
		}
		100% {
			transform: translateX(0);
		}
	}

	@keyframes shadow {
		0%,
		49% {
			opacity: 0.5;
		}
		50%,
		100% {
			opacity: 0.2;
		}
	}

	.animate-shadow {
		animation: shadow 0.5s infinite;
	}

	/* Pellet pulse animation */
	@keyframes pulse {
		0% {
			opacity: 1;
		}
		50% {
			opacity: 0.5;
		}
		100% {
			opacity: 1;
		}
	}

	.animate-pulse {
		animation: pulse 1s infinite;
	}
</style>
