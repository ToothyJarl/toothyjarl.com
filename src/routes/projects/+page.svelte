<script>
	import { resolve } from '$app/paths';
	import Footer from '$lib/Footer.svelte';
	import Project from '$lib/Project.svelte';
</script>

<div class="mx-auto max-w-3xl px-6 md:px-10">
	<header class="flex items-center justify-between pt-10 pb-16">
		<a href={resolve('/')} class="font-mono text-xs tracking-widest text-muted hover:text-ink"
			>← TOOTHYJARL</a
		>
	</header>
	<h1 class="mb-3 font-display text-4xl font-semibold sm:text-5xl">Projects</h1>
	<p class="mb-14 max-w-md text-lg text-muted">Curated list of stuff I've built.</p>
	<section class="mb-14">
		<p class="mb-4 font-mono text-xs tracking-widest text-accent">GAMES</p>
		<div class="border-t border-line">
			<Project
				href="https://www.forbes.com/sites/erikkain/2024/08/16/gamers-review-bomb-modern-warfare-remastered-on-steam-as-activision-kills-the-highly-anticipated-h2m-call-of-duty-mod/"
				date="May 2023 — Aug 2024"
				title="H2M-MOD"
				description="A mod for Call of Duty remastering the original Modern Warfare 2 Multiplayer. Worked with a team of developers. Shut down by Activision."
			/>
		</div>
	</section>
	<section class="mb-14">
		<p class="mb-4 font-mono text-xs tracking-widest text-accent">WEBSITES</p>
		<div class="border-t border-line">
			<Project
				date="Aug 2026"
				title="ToothyJarl.com"
				description="The site you're looking at right now..."
			/>
			<Project
				href="https://cutsbyranbir.com"
				date="Jul 2026"
				title="Cuts by Ranbir"
				description="A local barber site showcasing cuts, pricing, and services."
			/>
			<Project
				href="https://aeries.toothyjarl.com"
				date="Dec 2025"
				title="Aeries Portal"
				description="A custom portal that brings Aeries grades and class information into a simpler interface."
			/>
			<Project
				href="https://radiusproductions.com"
				date="Oct 2024"
				title="Radius Productions"
				description="Marketing site for a video production studio."
			/>
		</div>
	</section>
	<section class="mb-14">
		<p class="mb-4 font-mono text-xs tracking-widest text-accent">TOOLS</p>
		<div class="border-t border-line">
			<Project
				date="Oct 2026"
				title="AMC Shifts"
				description="Internal app for AMC employees with schedules, pay estimates, and shift reminders."
			/>
			<Project
				href="https://minga.toothyjarl.com"
				date="Aug 2026"
				title="Minga for Apple Wallet"
				description="Lets students add their Minga ID to Apple Wallet."
			/>
		</div>
	</section>
	<Footer />
</div>
