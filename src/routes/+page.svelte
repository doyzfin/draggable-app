<script lang="ts">
	import { onMount } from 'svelte';
	import { flip } from 'svelte/animate';
	import Chart from 'chart.js/auto';
	import { render } from 'svelte/server';

	let cards = $state<any[]>([]);
	let dragDuration = $state<number>(300);

	let chartCanvas: HTMLCanvasElement | null = null;

	onMount(() => {
		cards = [
			{
				label: 'Login1',
				value: 18
			},
			{
				label: 'Login2',
				value: 12
			},
			{
				label: 'Login3',
				value: 8
			},
			{
				label: 'Login4',
				value: 6
			},
			{
				label: 'Login5',
				value: 4
			},
			{
				label: 'Login6',
				value: 2
			},
			{
				label: 'Login7',
				value: 1
			},
			{
				label: 'Login8',
				value: 0
			},
			{
				label: 'Login9',
				value: 0
			},
			{
				label: 'Login10',
				value: 0
			}
		];
	});

	$effect(() => {
		renderChart();
	});

	function renderChart() {
		if (chartCanvas) {
			new Chart(chartCanvas, {
				type: 'bar',
				data: {
					labels: cards.map((c) => c.label),
					datasets: [
						{
							label: 'Problem',
							backgroundColor: 'rgb(255, 99, 132)',
							borderColor: 'rgb(255, 99, 132)',
							data: cards.map((c) => c.value)
						}
					]
				},
				options: {}
			});
		}
	}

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

		// renderChart();

		console.log(cards);
	}
</script>

<div class="container">
	<canvas bind:this={chartCanvas} height="100"></canvas>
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
			<div>
				{item.label}
				<span>{item.value}</span>
			</div>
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
		justify-self: center;
	}

	.card {
		width: 100px;
		height: 100px;
		background-color: #cecece;
		color: white;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1rem;
		border-radius: 8px;
		user-select: none;
		cursor: grab;
		padding: 30px;
	}
</style>
