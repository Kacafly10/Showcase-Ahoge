<script>
	// simple Svelte template
	export let title = 'Welcome to Svelte';
	let count = 0;

	function increment() {
		count += 1;
	}
</script>

<main>
	<h1>{title}</h1>
	<p>This is a minimal Svelte component template.</p>

	<button on:click={increment} aria-label="Increment">Clicked {count} {count === 1 ? 'time' : 'times'}</button>

	<footer>
		<small>Built with Svelte</small>
	</footer>
</main>

<style>
	main {
		max-width: 42rem;
		margin: 4rem auto;
		padding: 1rem;
		font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
		text-align: center;
		color: #333;
	}

	button {
		margin-top: 1rem;
		padding: 0.5rem 1rem;
		font-size: 1rem;
		border: 1px solid #ccc;
		border-radius: 6px;
		background: #f8f8f8;
		cursor: pointer;
	}

	button:hover { background: #f0f0f0; }

	footer { margin-top: 2rem; color: #666; }
</style>
