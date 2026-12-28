<script>
	let { about, children } = $props();

	const id = $props.id();
	let open = $state(false);
</script>

<div class="more" class:open {id}>
	<div>
		{@render children()}
	</div>
</div>
<button
	aria-expanded={open}
	aria-controls={id}
	aria-label="{open ? 'Read less' : 'Read more'} about {about}"
	onclick={() => (open = !open)}
>
	{open ? 'Read less' : 'Read more'}
</button>

<style>
	.more {
		display: grid;
		grid-template-rows: 0fr;
		visibility: hidden;
		opacity: 0;
		transition:
			grid-template-rows 0.35s ease,
			opacity 0.35s ease,
			visibility 0.35s;
	}

	.more.open {
		grid-template-rows: 1fr;
		visibility: visible;
		opacity: 1;
	}

	.more > div {
		min-height: 0;
		overflow: hidden;
	}

	.more > div > :global(:last-child) {
		margin-bottom: 1.275rem;
	}

	@media (prefers-reduced-motion: reduce) {
		.more {
			transition: none;
		}
	}

	button {
		padding-block: 0.375rem;
		cursor: pointer;
		color: var(--color-muted);
		text-decoration: underline 1px;
		text-underline-offset: 0.2em;
	}

	button:hover {
		color: var(--color-ink);
	}
</style>
