<script lang="ts">
	import { resolve } from '$app/paths';
	import { Email, InstagramIcon, Linkedin01Icon } from '@hugeicons/core-free-icons';
	import { HugeiconsIcon, type IconSvgElement } from '@hugeicons/svelte';
	import AnimatedTextPlaceholder from '../../../components/animated-text-placeholder.svelte';

	const socialMedias: { icon: IconSvgElement; link: string }[] = [
		{
			icon: Linkedin01Icon,
			link: resolve('/')
		},
		{
			icon: InstagramIcon,
			link: resolve('/')
		},
		{
			icon: Email,
			link: resolve('/')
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

	<p class="relative mt-6 max-w-xl leading-relaxed">
		<AnimatedTextPlaceholder
			text="Hi There!, I'm Irwanto Wijaya. I'm a developer who builds clean, scalable digital solutions
			that solve real user problems."
			fontSize={20}
		/>
	</p>

	<div class="mt-8 flex gap-4">
		{#each socialMedias as media (media)}
			<a
				href={resolve('/')}
				target="_blank"
				class="group flex h-11 w-11 items-center justify-center rounded-xl bg-white/8 transition-all hover:-translate-y-1 hover:bg-white/15"
			>
				<HugeiconsIcon
					icon={media.icon}
					className="size-5 opacity-80 transition group-hover:opacity-100"
				/>
			</a>
		{/each}
	</div>
</section>
