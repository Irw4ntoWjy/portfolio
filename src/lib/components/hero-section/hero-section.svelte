<script lang="ts">
	import { Email, InstagramIcon, Linkedin01Icon } from '@hugeicons/core-free-icons';
	import { HugeiconsIcon, type IconSvgElement } from '@hugeicons/svelte';

	const socialMedias: { icon: IconSvgElement; link: string }[] = [
		{
			icon: Linkedin01Icon,
			link: '/'
		},
		{
			icon: InstagramIcon,
			link: '/'
		},
		{
			icon: Email,
			link: '/'
		}
	];
</script>

<section class="relative z-10 flex min-h-screen flex-col justify-center text-white">
	<h1 class="leading-[0.95]">
		<span class="block text-[clamp(3.5rem,7vw,5.5rem)] font-extrabold"> Software Engineer </span>
		<span class="block text-[clamp(2.2rem,4vw,3.5rem)] font-semibold text-white/70">
			Fullstack Developer
		</span>
	</h1>

	<p class="relative mt-6 max-w-xl text-lg leading-relaxed">
		<!-- Base text -->
		<span class="block text-white/60">
			Hi There!, I'm Irwanto Wijaya. I'm a developer who builds clean, scalable digital solutions
			that solve real user problems.
		</span>

		<!-- Animated overlay -->
		<span class="wave-text absolute inset-0 text-white" style="--delay: 1.8s">
			Hi There!, I'm Irwanto Wijaya. I'm a developer who builds clean, scalable digital solutions
			that solve real user problems.
		</span>
	</p>

	<div class="mt-8 flex gap-4">
		{#each socialMedias as media}
			<a
				class="group flex h-11 w-11 items-center justify-center rounded-xl bg-white/8 transition-all hover:-translate-y-1 hover:bg-white/15"
				href={media.link}
			>
				<HugeiconsIcon
					icon={media.icon}
					className={'size-5 opacity-80 transition group-hover:opacity-100'}
				/>
			</a>
		{/each}

		<!-- <button class="rounded-xl bg-blue-500/80 px-6 py-3 transition hover:bg-blue-500">
			View My Work
		</button>

		<button class="rounded-xl border border-white/20 px-6 py-3 transition hover:bg-white/10">
			Contact Me
		</button> -->
	</div>
</section>

<style>
	.wave-text {
		pointer-events: none;
		background: linear-gradient(120deg, transparent 45%, rgba(255, 255, 255, 1), transparent 55%);
		background-size: 300% 100%;
		-webkit-background-clip: text;
		background-clip: text;
		color: transparent;

		animation: wave-reveal 6.5s linear infinite;
		animation-delay: var(--delay);
	}

	@keyframes wave-reveal {
		0% {
			background-position: 100% 0;
			opacity: 0;
		}
		15% {
			opacity: 1;
		}
		35% {
			background-position: 70% 0;
		}
		55% {
			background-position: 40% 0;
		}
		75% {
			background-position: 10% 0;
		}
		100% {
			background-position: -20% 0;
			opacity: 0;
		}
	}
</style>
