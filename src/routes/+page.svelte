<script lang="ts">
	import { onMount } from 'svelte';
	import { flip } from 'svelte/animate';
	import Chart from 'chart.js/auto';

	let cards = $state<any[]>([]);
	let dragDuration = $state<number>(300);

	let chartCanvas = $state<HTMLCanvasElement | null>(null);
	let chartInstance: Chart | null = null;

	onMount(() => {
		cards = [
			{ label: 'Login1', value: 18 },
			{ label: 'Login2', value: 12 },
			{ label: 'Login3', value: 8 },
			{ label: 'Login4', value: 6 },
			{ label: 'Login5', value: 4 },
			{ label: 'Login6', value: 2 },
			{ label: 'Login7', value: 1 },
			{ label: 'Login8', value: 1 },
			{ label: 'Login9', value: 2 },
			{ label: 'Login10', value: 9 }
		];

		renderChart();
	});

	function renderChart(data: any[] = cards) {
		if (!chartCanvas) return;

		if (chartInstance) {
			chartInstance.data.labels = data.slice(0, 5).map((c) => c.label);
			chartInstance.data.datasets[0].data = data.slice(0, 5).map((c) => c.value);
			chartInstance.update();
		} else {
			chartInstance = new Chart(chartCanvas, {
				type: 'line',
				data: {
					labels: data.slice(0, 5).map((c) => c.label),
					datasets: [
						{
							label: 'Problem',
							backgroundColor: 'rgb(255, 99, 132)',
							borderColor: 'rgb(255, 99, 132)',
							data: data.slice(0, 5).map((c) => c.value)
						}
					]
				},
				options: {
					animation: false
				}
			});
		}
	}

	let draggingCard: any | undefined;
	let animatingCards = new Set();

	function swapWith(card: any) {
		if (draggingCard === undefined || draggingCard === card || animatingCards.has(card)) return;
		animatingCards.add(card);
		setTimeout(() => animatingCards.delete(card), dragDuration);

		const cardAIndex = cards.indexOf(draggingCard);
		const cardBIndex = cards.indexOf(card);

		cards[cardAIndex] = card;
		cards[cardBIndex] = draggingCard;
	}

	$effect(() => {
		if (cards.length > 0) {
			renderChart(cards);
		}
	});
</script>

<div class="container">
	<canvas bind:this={chartCanvas} height="100"></canvas>

	{#each cards as item (item.label)}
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
