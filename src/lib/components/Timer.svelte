<script lang="ts">
	import { onMount } from "svelte";

	let { duration, expire }: { duration: number; expire: () => void } = $props();

	let seconds: number = $state(0);

	let interval: number;
	onMount(() => {
		seconds = duration;
		let start = Date.now();
		interval = setInterval(
			() => {
				let delta = Date.now() - start;
				seconds = Math.round(duration - delta / 1000);
				if (seconds <= 0) {
					expire();
					clearInterval(interval);
				}
			},
			100,
			null
		);
		return () => clearInterval(interval);
	});
</script>

<div
	class={[
		"rounded-full border-3 px-3 py-1 text-center text-lg font-semibold text-neutral-300",
		seconds <= 10 ? "border-red-500 bg-red-700/80" : "border-green-600 bg-neutral-800/50"
	]}
>
	<span class={["inline-block", seconds <= 10 ? "animate-grow-shrink" : ""]}>
		{Math.floor(seconds / 60)
			.toString()
			.padStart(2, "0") +
			":" +
			(seconds % 60).toFixed(0).padStart(2, "0")}
	</span>
</div>
