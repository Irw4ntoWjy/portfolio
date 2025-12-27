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

<main>
	{@render children()}
</main>

<style>
	main {
		position: relative;
		min-height: 100vh;
		z-index: 10;
		pointer-events: none;
	}

	main :global(*) {
		pointer-events: auto;
	}
</style>
