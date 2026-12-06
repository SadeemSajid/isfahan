<script lang="ts">
	import { untrack } from 'svelte';
	import { companion } from '$lib/stores/companion.svelte';

	interface WordToken {
		word: string;
		startIndex: number;
		chars: string[];
	}

	let revealedCount = $state(0);
	let typingDone = $state(false);
	let typeTimer: ReturnType<typeof setTimeout> | null = null;

	let currentChars = $derived(companion.activeQuote ? Array.from(companion.activeQuote.text) : []);

	let wordTokens = $derived.by(() => {
		const text = companion.activeQuote?.text ?? '';
		const tokens: WordToken[] = [];
		let idx = 0;
		for (const part of text.split(' ')) {
			tokens.push({
				word: part,
				startIndex: idx,
				chars: Array.from(part)
			});
			idx += Array.from(part).length + 1;
		}
		return tokens;
	});

	function clearTypeTimer(): void {
		if (typeTimer) {
			clearTimeout(typeTimer);
			typeTimer = null;
		}
	}

	function finishTyping(): void {
		clearTypeTimer();
		revealedCount = currentChars.length;
		typingDone = true;
	}

	function startTypewriter(chars: string[]): void {
		clearTypeTimer();
		revealedCount = 0;
		typingDone = false;

		if (chars.length === 0) {
			typingDone = true;
			return;
		}

		const step = () => {
			if (revealedCount >= chars.length) {
				typingDone = true;
				typeTimer = null;
				return;
			}

			const ch = chars[revealedCount];
			revealedCount += 1;

			if (revealedCount >= chars.length) {
				typingDone = true;
				typeTimer = null;
				return;
			}

			let delay = 26;
			if (ch === '.' || ch === '!' || ch === '?') {
				delay = 180;
			} else if (ch === ',' || ch === ';' || ch === ':' || ch === '—') {
				delay = 95;
			} else if (ch === ' ') {
				delay = 16;
			}

			typeTimer = setTimeout(step, delay);
		};

		typeTimer = setTimeout(step, 40);
	}

	$effect(() => {
		const quote = companion.activeQuote;
		const chars = quote ? Array.from(quote.text) : [];
		untrack(() => startTypewriter(chars));

		return () => {
			clearTypeTimer();
		};
	});

	function handleBubbleClick(): void {
		if (!typingDone) {
			finishTyping();
		}
	}
</script>

{#if companion.activeQuote}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
	<div
		class="dialogue-box"
		role="status"
		aria-live="polite"
		onclick={handleBubbleClick}
		title={typingDone ? '' : 'Click to reveal full quote'}
	>
		<button
			type="button"
			class="close-btn"
			onclick={(e) => {
				e.stopPropagation();
				companion.dismissQuote();
			}}
			title="Dismiss quote"
			aria-label="Dismiss quote"
		>
			×
		</button>

		<p class="quote-text">
			<span class="quote-mark">“</span>{#each wordTokens as token, wIdx (wIdx)}{#if token.startIndex < revealedCount}<span
						class="kz-word"
					>{#each token.chars as ch, cIdx (cIdx)}{#if token.startIndex + cIdx < revealedCount}<span
								class="kz-char"
								style="--wave-offset: {((token.startIndex + cIdx) % 8) * 85}ms"
							>{ch}</span>{/if}{/each}</span>{#if wIdx < wordTokens.length - 1 && token.startIndex + token.chars.length < revealedCount}{' '}{/if}{/if}{/each}{#if typingDone}<span
					class="quote-mark"
				>”</span>{:else}<span class="kz-cursor" aria-hidden="true"></span>{/if}
		</p>

		<p class="quote-meta" class:visible={typingDone}>
			— {companion.activeQuote.author}, <span>{companion.activeQuote.source}</span>
		</p>
	</div>
{/if}

<style>
	.dialogue-box {
		position: absolute;
		top: 8px;
		left: 12px;
		right: 12px;
		background: rgba(14, 13, 19, 0.94);
		border: 1px solid #353240;
		border-left: 2px solid #e6be6a;
		box-shadow:
			0 0 0 1px #08070b,
			0 4px 10px rgba(0, 0, 0, 0.45);
		padding: 7px 20px 7px 10px;
		color: #ece6da;
		font-size: 11px;
		line-height: 1.44;
		pointer-events: auto;
		cursor: default;
		z-index: 20;
	}

	.quote-text {
		margin-bottom: 4px;
		color: #f4efe4;
		min-height: 15px;
	}

	.quote-mark {
		color: #e6be6a;
	}

	.kz-word {
		display: inline-block;
		white-space: nowrap;
	}

	/* Katana ZERO inspired wavy entrance followed by a subtle living sine ripple */
	.kz-char {
		display: inline-block;
		animation:
			kz-pop 240ms cubic-bezier(0.22, 1.35, 0.36, 1) forwards,
			kz-wave 2.2s ease-in-out calc(240ms + var(--wave-offset, 0ms)) infinite;
		will-change: transform, opacity;
	}

	@keyframes kz-pop {
		0% {
			opacity: 0;
			transform: translateY(5px) scale(0.85);
		}
		50% {
			opacity: 1;
			transform: translateY(-2.5px) scale(1.06);
		}
		100% {
			opacity: 1;
			transform: translateY(0) scale(1);
		}
	}

	@keyframes kz-wave {
		0%,
		100% {
			transform: translateY(0px);
		}
		50% {
			transform: translateY(-1.3px);
		}
	}

	.kz-cursor {
		display: inline-block;
		width: 5px;
		height: 10px;
		margin-left: 2px;
		vertical-align: -1px;
		background: #e6be6a;
		animation: kz-blink 0.6s steps(2, start) infinite;
	}

	@keyframes kz-blink {
		0%,
		100% {
			opacity: 1;
		}
		50% {
			opacity: 0;
		}
	}

	.quote-meta {
		font-size: 9px;
		color: #e6be6a;
		letter-spacing: 0.02em;
		opacity: 0;
		transform: translateY(2px);
		transition:
			opacity 220ms ease,
			transform 220ms ease;
	}

	.quote-meta.visible {
		opacity: 1;
		transform: translateY(0);
	}

	.quote-meta span {
		color: #9e98a8;
		font-style: italic;
	}

	.close-btn {
		position: absolute;
		top: 3px;
		right: 5px;
		background: transparent;
		border: none;
		color: #7c7687;
		font-size: 13px;
		cursor: pointer;
		line-height: 1;
		padding: 2px;
	}

	.close-btn:hover {
		color: #f4efe4;
	}
</style>
