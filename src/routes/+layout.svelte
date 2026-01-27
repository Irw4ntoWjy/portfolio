<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import PageBackground from '$lib/assets/page-background.svelte';
	import SplashScreen from '$lib/assets/splash-screen.svelte';
	import { onMount } from 'svelte';
	import './layout.css';

	let { children } = $props();
	let showSplashScreen = $state<boolean>(false);

	onMount(() => {
		showSplashScreen = true;
	});

	function handleComplete() {
		showSplashScreen = false;
	}
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<PageBackground />

{#if showSplashScreen}
	<SplashScreen onLoadComplete={handleComplete} />
{/if}

<div class="app-content">
	<main>
		{@render children()}
	</main>
</div>

<style>
	.app-content {
		position: relative;
		z-index: 10;
		width: 100%;
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		padding-inline: 6rem;
	}

	main {
		pointer-events: none;
	}

	main :global(*) {
		pointer-events: auto;
	}
</style>
