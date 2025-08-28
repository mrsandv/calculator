<script lang="ts">
	import { evaluate } from 'mathjs';
	import Button from '../components/button.svelte';
	import Display from '../components/display.svelte';

	const buttons: Array<{ label: string; type: 'number' | 'operator' | 'system' }> = [
		{ label: '7', type: 'number' },
		{ label: '8', type: 'number' },
		{ label: '9', type: 'number' },
		{ label: '/', type: 'operator' },
		{ label: '4', type: 'number' },
		{ label: '5', type: 'number' },
		{ label: '6', type: 'number' },
		{ label: '*', type: 'operator' },
		{ label: '1', type: 'number' },
		{ label: '2', type: 'number' },
		{ label: '3', type: 'number' },
		{ label: '-', type: 'operator' },
		{ label: '0', type: 'number' },
		{ label: '.', type: 'number' },
		{ label: '=', type: 'operator' },
		{ label: '+', type: 'operator' },
		{ label: 'C', type: 'system' }
	];

	let preview: string = '';
	let expr = '0';
	let result = evaluate(expr);

	function handleClick(value: string) {
		if (value === 'C') {
			expr = '';
			result = '';
			preview = '';
			console.log({ expr, preview, result });
		} else if (value === '=') {
			try {
				result = evaluate(expr);
				preview = expr;
				expr = result.toString();
			} catch (e) {
				result = 'Error';
			}
		} else {
			expr += value;
		}
	}
</script>

<div class="flex h-full w-full flex-col bg-stone-100 p-5">
	<Display {preview} {expr} {result} />
	<div class="grid grid-cols-4 gap-1">
		{#each buttons as button}
			<Button value={button.label} type={button.type} onClick={handleClick(button.label)} />
		{/each}
	</div>
</div>
