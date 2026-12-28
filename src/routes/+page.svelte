<script>
	import More from '$lib/More.svelte';
</script>

<h1>I like coding stuff. Sites, tools, games. Anything that interests me.</h1>
<p class="note by">Aidan Gill</p>
<img
	class="photo"
	src="/profile.webp"
	width="1170"
	height="1560"
	alt="Aidan on the beach at sunset"
/>
<p>As a kid I spent more time trying to break games than actually playing them.</p>

<section>
	<img
		src="/h2m.webp"
		width="1280"
		height="720"
		alt="H2M artwork, a soldier in front of large green H2M letters"
	/>
	<div class="title">
		<h2>H2M</h2>
		<span class="note">2023 to 2024</span>
	</div>
	<p>
		A remaster of Modern Warfare 2's multiplayer, made as a mod for Modern Warfare Remastered. I
		founded it with <a href="https://www.youtube.com/@WatchfulWolf">Watchful Wolf</a>. The hype
		sent the game to the top of Steam's best sellers, then
		<a
			href="https://www.forbes.com/sites/erikkain/2024/08/16/gamers-review-bomb-modern-warfare-remastered-on-steam-as-activision-kills-the-highly-anticipated-h2m-call-of-duty-mod/"
			>Activision shut the mod down</a
		> the day before release.
	</p>
	<More about="H2M">
		<p>
			I mostly designed and built the menus. They run on LUI, Call of Duty's internal UI
			framework, which has no public documentation. I learned it by taking it apart, both the
			engine side and the Lua side, and now I know how it all works.
		</p>
		<p>
			At one point I started rewriting LUI in TypeScript. All I had was decompiled Lua with no
			types, which was hard to work with on such a large project, and TypeScript made it much
			easier. The engine only takes Lua, so I used <a
				href="https://github.com/TypeScriptToLua/TypeScriptToLua">TypeScriptToLua</a
			> to transpile my code. It sounds janky, but it actually worked quite well in my dev environment.
			I never finished the rewrite.
		</p>
	</More>
</section>

<section>
	<div class="phone">
		<img
			src="/shifts.webp"
			width="1311"
			height="2664"
			alt="AMC Shifts on an iPhone, showing the next shift and paycheck estimate"
			loading="lazy"
		/>
	</div>
	<div class="title">
		<h2>AMC Shifts</h2>
		<span class="note">2026</span>
	</div>
	<p>
		A simpler way for AMC employees to check their schedule and pay. 700+ employees at 200+
		theatres across the world use it.
	</p>
	<p>
		I work at AMC, and the scheduling software was really dated and confusing. I got tired of
		using it, so I built a simpler app that connects to it. I shared the app with people at my
		theatre, and it spread from there.
	</p>
</section>

<section>
	<img
		src="/amda.webp"
		loading="lazy"
		width="1200"
		height="800"
		alt="A dancer in a red dress under a spotlight"
	/>
	<div class="title">
		<h2><a href="https://www.amda.edu">AMDA</a></h2>
		<span class="note">2026</span>
	</div>
	<p>I redesigned the website for AMDA, a performing arts college in New York and Los Angeles.</p>
</section>

<section>
	<h2>Reverse engineering</h2>
	<p>
		I've spent the last few years reverse engineering the Call of Duty engine, mostly reading
		decompiled code and hooking functions in C++. I got really into the low-level side of it,
		like what happens to source code when it gets compiled, all the way down to the asm.
	</p>
</section>

<section>
	<h2>Also</h2>
	<p>
		I made <a href="https://amdastudiorentals.com">a rental site for AMDA's rehearsal studios</a
		>, <a href="https://radiusproductions.com">one for a video production studio</a>,
		<a href="https://minga.toothyjarl.com">student IDs for Apple Wallet</a>, and
		<a href="https://aeries.toothyjarl.com">a simpler way to check grades</a>.
	</p>
</section>

<style>
	.by {
		margin: 1rem 0 2.5rem;
	}

	img {
		width: 100%;
	}

	.photo {
		margin-bottom: 2.5rem;
		aspect-ratio: 3 / 2;
		object-fit: cover;
		object-position: 50% 92%;
	}

	section {
		margin-top: clamp(5rem, 12vw, 7.5rem);
	}

	section > img {
		aspect-ratio: 16 / 9;
		object-fit: cover;
		object-position: 50% 70%;
	}

	.phone {
		aspect-ratio: 16 / 9;
		overflow: hidden;
		background: var(--color-tile);
	}

	.phone img {
		width: 46%;
		margin: 6% auto 0;
	}

	h2 {
		margin: 1.5rem 0 0.5rem;
	}

	.title {
		display: flex;
		align-items: baseline;
		justify-content: space-between;
		gap: 1.5rem;
	}

	p:last-child {
		margin-bottom: 0;
	}
</style>
