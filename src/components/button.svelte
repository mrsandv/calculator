<script lang="ts">
	export let value;
	export let onClick;
	export let type: 'number' | 'operator' | 'system' = 'number';

	const types = {
		number: 'bg-purple-500 hover:bg-purple-600 focus:ring-purple-300',
		operator: 'bg-amber-500 hover:bg-amber-600 focus:ring-amber-300',
		system: 'bg-red-500 hover:bg-red-600 focus:ring-red-300'
	};
</script>

<button
	class={`me-2 mb-2 rounded-lg px-5 py-2.5 text-sm font-medium text-white hover:opacity-95 focus:ring-2 focus:outline-none ${types[type]}`}
	on:click={() => onClick(value)}
>
	{value}
</button>
