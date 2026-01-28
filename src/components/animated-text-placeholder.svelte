<script lang="ts">
	let { text, fontSize }: { text: string; fontSize?: number } = $props();
</script>

<div>
	<!-- Base text -->
	<span class="block text-white/60" style={fontSize ? `font-size: ${fontSize}px` : undefined}>
		{text}
	</span>

	<!-- Animated overlay -->
	<span
		class="wave-text absolute inset-0 text-white"
		style={`font-size: ${fontSize}px; --delay: 1.8s`}
	>
		{text}
	</span>
</div>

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
