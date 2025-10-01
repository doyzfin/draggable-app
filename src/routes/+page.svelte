<script lang="ts">
	import { onMount } from 'svelte';
	import { flip } from 'svelte/animate';

	let cards = $state<number[]>([]);
	let dragDuration = $state<number>(300);

	onMount(() => {
		cards = Array.from({ length: 30 }, (_, i) => i + 1);
	});

	let draggingCard: number | undefined;
	let animatingCards = new Set();

	function swapWith(card: number) {
		if (draggingCard === undefined || draggingCard === card || animatingCards.has(card)) return;
		animatingCards.add(card);
		setTimeout(() => animatingCards.delete(card), dragDuration);
		const cardAIndex = cards.indexOf(draggingCard);
		const cardBIndex = cards.indexOf(card);
		cards[cardAIndex] = card;
		cards[cardBIndex] = draggingCard;
	}
</script>

<div class="container">
	{#each cards as item (item)}
		<div
			class="card"
			role="none"
			animate:flip={{ duration: dragDuration }}
			draggable="true"
			ondragstart={() => (draggingCard = item)}
			ondragend={() => (draggingCard = undefined)}
			ondragenter={() => swapWith(item)}
			ondragover={(e) => e.preventDefault()}
		>
			{item}
		</div>
	{/each}
</div>

<style lang="postcss">
	.container {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		padding: 1rem;
		justify-content: center;
	}

	.card {
		width: 100px;
		height: 100px;
		background-color: #4a90e2;
		color: white;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 2rem;
		border-radius: 8px;
		user-select: none;
		cursor: grab;
	}
</style>
