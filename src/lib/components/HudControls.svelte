<script lang="ts">
	import { companion } from '$lib/stores/companion.svelte';

	interface Props {
		onToggleClickThrough: () => void;
		onToggleAutostart: () => void;
	}

	let { onToggleClickThrough, onToggleAutostart }: Props = $props();
</script>

<div class="stage-caption" class:collapsed={companion.hudCollapsed}>
	<span class="stage-pip" aria-hidden="true"></span>
	<span class="stage-name">{companion.currentStage.name}</span>
</div>

{#if companion.hudCollapsed}
	<button
		type="button"
		class="collapse-btn expand-floating"
		onclick={() => companion.toggleHudCollapsed()}
		title="Expand bottom bar"
		aria-label="Expand bottom bar"
	>
		<svg width="7" height="4" viewBox="0 0 7 4" shape-rendering="crispEdges" aria-hidden="true">
			<rect x="3" y="0" width="1" height="1" fill="currentColor" />
			<rect x="2" y="1" width="1" height="1" fill="currentColor" />
			<rect x="4" y="1" width="1" height="1" fill="currentColor" />
			<rect x="1" y="2" width="1" height="1" fill="currentColor" />
			<rect x="5" y="2" width="1" height="1" fill="currentColor" />
		</svg>
	</button>
{:else}
	<div class="hud-dock" data-tauri-drag-region>
		<div class="dock-group" data-tauri-drag-region>
			<button
				type="button"
				class="meter-track"
				onclick={(e) => {
					if (e.shiftKey) {
						companion.addTestWords(200);
					}
				}}
				title="{companion.wordsToday} / 1000 words today ({Math.round(companion.happiness)}%) — {companion.nextStage ? `${companion.wordsToNextStage} words to ${companion.nextStage.name}` : 'Max stage reached!'} (Shift+Click to add +200 test words)"
			>
				<div class="meter-fill" style="width: {companion.happiness}%"></div>
				<span class="meter-tick" style="left: 20%"></span>
				<span class="meter-tick" style="left: 45%"></span>
				<span class="meter-tick" style="left: 70%"></span>
				<span class="meter-tick" style="left: 90%"></span>
			</button>

			<button
				type="button"
				class="icon-btn"
				onclick={() => companion.resetDailyProgress()}
				title="Reset daily word progress to 0"
				aria-label="Reset daily word progress"
			>
				<svg width="7" height="7" viewBox="0 0 7 7" shape-rendering="crispEdges" aria-hidden="true">
					<rect x="2" y="0" width="3" height="1" fill="currentColor" />
					<rect x="5" y="1" width="1" height="2" fill="currentColor" />
					<rect x="6" y="2" width="1" height="1" fill="currentColor" />
					<rect x="4" y="2" width="1" height="1" fill="currentColor" />
					<rect x="1" y="1" width="1" height="1" fill="currentColor" />
					<rect x="0" y="2" width="1" height="3" fill="currentColor" />
					<rect x="1" y="5" width="1" height="1" fill="currentColor" />
					<rect x="2" y="6" width="3" height="1" fill="currentColor" />
				</svg>
			</button>
		</div>

		<span class="dock-sep" aria-hidden="true"></span>

		<div class="dock-group">
			<button
				type="button"
				class="dock-btn"
				onclick={() => companion.cycleMap()}
				title="Map: {companion.currentMapOption.title} (click to switch)"
			>
				{companion.currentMapOption.name}
			</button>

			<button
				type="button"
				class="dock-btn"
				onclick={() => companion.cycleCritter()}
				title="Companion: {companion.currentCritterOption.title} (click to switch)"
			>
				{companion.currentCritterOption.name}
			</button>
		</div>

		<span class="dock-sep" aria-hidden="true"></span>

		<div class="dock-group">
			<button
				type="button"
				class="dock-btn"
				onclick={() => companion.showRandomQuote()}
				title="Inspire me with a quote"
			>
				Wisdom
			</button>

			<button
				type="button"
				class="dock-btn"
				class:is-on={companion.autostartEnabled}
				onclick={onToggleAutostart}
				title="Toggle Run on Login"
			>
				<span class="status-dot" aria-hidden="true"></span>Auto
			</button>

			<button
				type="button"
				class="dock-btn"
				class:is-on={companion.clickThroughEnabled}
				onclick={onToggleClickThrough}
				title="Pass mouse clicks through overlay"
			>
				<span class="status-dot" aria-hidden="true"></span>Ghost
			</button>

			<button
				type="button"
				class="collapse-btn"
				onclick={() => companion.toggleHudCollapsed()}
				title="Collapse bottom bar"
				aria-label="Collapse bottom bar"
			>
				<svg width="7" height="4" viewBox="0 0 7 4" shape-rendering="crispEdges" aria-hidden="true">
					<rect x="1" y="1" width="1" height="1" fill="currentColor" />
					<rect x="5" y="1" width="1" height="1" fill="currentColor" />
					<rect x="2" y="2" width="1" height="1" fill="currentColor" />
					<rect x="4" y="2" width="1" height="1" fill="currentColor" />
					<rect x="3" y="3" width="1" height="1" fill="currentColor" />
				</svg>
			</button>
		</div>
	</div>
{/if}

<style>
	/* Clean, borderless retro RPG location caption floating over the world */
	.stage-caption {
		position: absolute;
		bottom: 28px;
		left: 10px;
		display: inline-flex;
		align-items: center;
		gap: 5px;
		pointer-events: none;
		z-index: 25;
		transition:
			bottom 180ms ease,
			opacity 180ms ease;
	}

	.stage-caption.collapsed {
		bottom: 7px;
		opacity: 0.6;
	}

	.stage-pip {
		width: 4px;
		height: 4px;
		background: #e6be6a;
		box-shadow: 0 0 0 1px #09080c;
		flex-shrink: 0;
	}

	.stage-name {
		font-size: 9.5px;
		font-weight: bold;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		color: #ece6da;
		white-space: nowrap;
		text-shadow:
			1px 0 0 #09080c,
			-1px 0 0 #09080c,
			0 1px 0 #09080c,
			0 -1px 0 #09080c,
			1px 1px 0 #09080c;
	}

	/* Single-surface minimal pixel dock */
	.hud-dock {
		position: absolute;
		bottom: 5px;
		left: 8px;
		right: 8px;
		height: 20px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 4px;
		background: rgba(14, 13, 19, 0.92);
		border: 1px solid #302d3a;
		box-shadow:
			0 0 0 1px #08070b,
			inset 0 1px 0 rgba(255, 255, 255, 0.05);
		padding: 0 5px;
		font-size: 9px;
		color: #bdb6aa;
		opacity: 0.3;
		transition: opacity 160ms ease;
		cursor: grab;
		pointer-events: auto;
		z-index: 30;
	}

	.hud-dock:hover {
		opacity: 1;
	}

	.dock-group {
		display: flex;
		align-items: center;
		gap: 3px;
		min-width: 0;
	}

	.dock-sep {
		width: 1px;
		height: 10px;
		background: #2b2835;
		flex-shrink: 0;
	}

	/* Recessed pixel progress groove with subtle stage ticks */
	.meter-track {
		position: relative;
		width: 42px;
		height: 5px;
		padding: 0;
		background: #0a090e;
		border: 1px solid #322f3c;
		flex-shrink: 0;
		cursor: pointer;
		display: block;
		overflow: hidden;
	}

	.meter-track:hover {
		border-color: #e6be6a;
	}

	.meter-fill {
		height: 100%;
		background: #6db87a;
		transition: width 200ms ease;
	}

	.meter-tick {
		position: absolute;
		top: 0;
		bottom: 0;
		width: 1px;
		background: rgba(10, 9, 14, 0.55);
		pointer-events: none;
	}

	/* Flat borderless dock controls */
	.dock-btn {
		display: inline-flex;
		align-items: center;
		gap: 3px;
		background: transparent;
		color: #bdb6aa;
		border: none;
		padding: 2px 4px;
		font-family: inherit;
		font-size: 9px;
		letter-spacing: 0.02em;
		line-height: 1;
		cursor: pointer;
	}

	.dock-btn:hover {
		background: #23202c;
		color: #f4efe4;
	}

	.dock-btn.is-on {
		color: #f4efe4;
	}

	.status-dot {
		width: 3px;
		height: 3px;
		background: #464254;
		flex-shrink: 0;
	}

	.dock-btn.is-on .status-dot {
		background: #e6be6a;
	}

	.icon-btn,
	.collapse-btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 14px;
		height: 14px;
		padding: 0;
		background: transparent;
		color: #8c8696;
		border: none;
		cursor: pointer;
	}

	.icon-btn:hover,
	.collapse-btn:hover {
		background: #23202c;
		color: #e6be6a;
	}

	.expand-floating {
		position: absolute;
		bottom: 5px;
		right: 8px;
		width: 16px;
		height: 14px;
		background: rgba(14, 13, 19, 0.9);
		border: 1px solid #302d3a;
		box-shadow: 0 0 0 1px #08070b;
		color: #bdb6aa;
		opacity: 0.4;
		transition: opacity 160ms ease;
		pointer-events: auto;
		z-index: 30;
	}

	.expand-floating:hover {
		opacity: 1;
		color: #e6be6a;
		border-color: #e6be6a;
	}
</style>
