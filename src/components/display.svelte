<script>
	export let expr;
	export let preview;
	export let result;
</script>

<div class="my-4 flex flex-col rounded-md bg-gray-200 p-4">
	<span class="text-right text-slate-800">{preview}</span>
	<input
		type="text"
		class="text-right font-bold text-slate-900 outline-none"
		value={result ? result : expr}
		placeholder="..."
	/>
</div>
