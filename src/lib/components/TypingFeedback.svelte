<script lang="ts">
	import { untrack } from 'svelte';
	import { companion } from '$lib/stores/companion.svelte';

	interface PlusOnePopup {
		id: number;
		top: number;
		right: number;
		dx1: number;
		dx2: number;
		dx3: number;
		dx4: number;
		dy: number;
		peakScale: number;
		duration: number;
	}

	const MAX_ACTIVE_POPUPS = 20;

	let popups = $state<PlusOnePopup[]>([]);
	let lastHandledSeq = 0;

	function spawnPlusOne(id: number): void {
		const dir = Math.random() < 0.5 ? 1 : -1;
		const next: PlusOnePopup = {
			id,
			top: 52 + Math.round((Math.random() - 0.5) * 12),
			right: 18 + Math.round((Math.random() - 0.5) * 18),
			dx1: Math.round(dir * (4 + Math.random() * 5)),
			dx2: Math.round(-dir * (5 + Math.random() * 6)),
			dx3: Math.round(dir * (4 + Math.random() * 6)),
			dx4: Math.round(-dir * (3 + Math.random() * 5)),
			dy: -Math.round(36 + Math.random() * 14),
			peakScale: +(1.2 + Math.random() * 0.14).toFixed(2),
			duration: 850 + Math.round(Math.random() * 280)
		};

		if (popups.length >= MAX_ACTIVE_POPUPS) {
			popups = [...popups.slice(popups.length - MAX_ACTIVE_POPUPS + 1), next];
		} else {
			popups = [...popups, next];
		}
	}

	function removePopup(id: number): void {
		popups = popups.filter((p) => p.id !== id);
	}

	$effect(() => {
		const seq = companion.keystrokeTickSeq;
		if (seq > 0 && seq !== lastHandledSeq) {
			lastHandledSeq = seq;
			untrack(() => spawnPlusOne(seq));
		}
	});
</script>

<div class="typing-feedback-layer" aria-hidden="true">
	{#each popups as p (p.id)}
		<span
			class="plus-one"
			style="
				top: {p.top}px;
				right: {p.right}px;
				--dx1: {p.dx1}px;
				--dx2: {p.dx2}px;
				--dx3: {p.dx3}px;
				--dx4: {p.dx4}px;
				--dy: {p.dy}px;
				--peak-scale: {p.peakScale};
				animation-duration: {p.duration}ms;
			"
			onanimationend={() => removePopup(p.id)}
		>
			+1
		</span>
	{/each}
</div>

<style>
	.typing-feedback-layer {
		position: absolute;
		top: 0;
		right: 0;
		width: 96px;
		height: 112px;
		pointer-events: none;
		z-index: 25;
	}

	.plus-one {
		position: absolute;
		font-size: 11px;
		font-weight: bold;
		line-height: 1;
		color: #f5c842;
		text-shadow:
			1px 0 0 #181411,
			-1px 0 0 #181411,
			0 1px 0 #181411,
			0 -1px 0 #181411,
			1px 1px 0 #181411;
		will-change: transform, opacity;
		animation-name: squiggle-float;
		animation-timing-function: ease-out;
		animation-fill-mode: forwards;
	}

	@keyframes squiggle-float {
		0% {
			opacity: 0;
			transform: translate3d(0, 2px, 0) scale(0.75);
		}
		16% {
			opacity: 1;
			transform: translate3d(var(--dx1), calc(var(--dy) * 0.16), 0) scale(var(--peak-scale));
		}
		42% {
			opacity: 0.96;
			transform: translate3d(var(--dx2), calc(var(--dy) * 0.44), 0) scale(1.04);
		}
		72% {
			opacity: 0.65;
			transform: translate3d(var(--dx3), calc(var(--dy) * 0.74), 0) scale(0.94);
		}
		100% {
			opacity: 0;
			transform: translate3d(var(--dx4), var(--dy), 0) scale(0.8);
		}
	}
</style>
