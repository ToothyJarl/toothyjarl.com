<script lang="ts">
	import './layout.css';

	let { children } = $props();
</script>

<svelte:head>
	<meta name="viewport" content="width=device-width, initial-scale=1.0" />
	<meta name="description" content="I like coding stuff. Sites, tools, games." />
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://www.toothyjarl.com" />
	<meta property="og:title" content="Aidan Gill" />
	<meta property="og:description" content="I like coding stuff. Sites, tools, games." />
	<meta property="og:image" content="https://www.toothyjarl.com/preview.jpg" />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta name="twitter:card" content="summary_large_image" />

	<link rel="icon" href="/favicon.png" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Inter&family=Libre+Caslon+Text&display=swap"
		rel="stylesheet"
	/>

	<title>Aidan Gill</title>
</svelte:head>

<main>
	{@render children()}
	<footer>
		<p class="note">
			TypeScript, Svelte, React, Next.js, Tailwind, C++, Rust, Lua, LUI, GSC, IDA
		</p>
		<div>
			<a href="mailto:aidan@toothyjarl.com">aidan@toothyjarl.com</a>
			<a href="https://github.com/ToothyJarl">GitHub</a>
			<a href="https://instagram.com/aidanhgill">Instagram</a>
		</div>
	</footer>
</main>

<style>
	main {
		max-width: 38rem;
		margin-inline: auto;
		padding: clamp(3rem, 11vh, 7.5rem) 1.5rem clamp(3rem, 9vh, 6rem);
	}

	footer {
		margin-top: 4rem;
		padding-top: 1.25rem;
		border-top: 1px solid var(--color-line);
	}

	footer div {
		display: flex;
		flex-wrap: wrap;
		gap: 0.125rem 1.25rem;
		margin-top: 0.5rem;
	}

	footer a {
		padding-block: 0.375rem;
	}
</style>
