<script lang="ts">
	export let value: number;
	$: barValue = value - (value % 5);
</script>

<div class="container">
	<div class="label">Label</div>
	<hr />
	<div class="percentage">{value}%</div>
	<br />
	<progress value={barValue} max="100">{barValue}%</progress>
</div>

<style>
	:root {
		--barHeight: 100px;
		--barWidth: 400px;
	}
	hr {
		position: relative;
		border: none;
		height: 1px;
		background-color: white;
		width: 100%;
	}
	.label {
		position: relative;
		color: white;
		font-family: 'Ubuntu', sans-serif;
		font-size: 26px;
	}
	.percentage {
		position: relative;
		color: white;
		font-family: 'Ubuntu', sans-serif;
		font-size: 50px;
	}
	.container {
		padding: 20px;
		height: calc(var(--barheight) * 2.5);
		width: var(--barWidth);
		background-color: black;
		display: flex;
		flex-direction: column;
		border-radius: 10px;
		border: 1px solid white;
	}
	progress[value] {
		position: relative;
		width: var(--barWidth);
		height: var(--barHeight);
		appearance: none;
		border-radius: 6px;
		overflow: hidden;
	}
	progress[value]::-webkit-progress-bar {
		background: repeating-linear-gradient(
			to right,
			black 0 calc(0.5 * var(--barWidth) / 100),
			gray calc(0.5 * var(--barWidth) / 100) calc(4.5 * var(--barWidth) / 100),
			black calc(4.5 * var(--barWidth) / 100) calc(5 * var(--barWidth) / 100)
		);
	}
	progress[value]::-webkit-progress-value {
		background: repeating-linear-gradient(
			to right,
			black 0 calc(0.5 * var(--barWidth) / 100),
			white calc(0.5 * var(--barWidth) / 100) calc(4.5 * var(--barWidth) / 100),
			black calc(4.5 * var(--barWidth) / 100) calc(5 * var(--barWidth) / 100)
		);
	}
</style>
