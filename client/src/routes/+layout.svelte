<script>
import { page } from "$app/state";
import ThemeSelector from "$lib/ThemeSelector.svelte";

let { children } = $props();
</script>

{#snippet link(display = "DEFAULT_FIXME", dest = "/" + display.toLowerCase())}
	<a
		href={dest}
		class="pretty-link w-max self-end"
	>
		{display}
	</a>
{/snippet}

<div class="h-screen max-w-screen flex not-lg:flex-col lg:justify-center lg:items-center px-4 xl:px-8 lg:max-h-screen">
	<aside class="pretty relative not-lg:w-full lg:w-[40vw] border-grv-bg4 not-lg:border-b lg:border-r lg:px-4 not-lg:pb-8">
		<div class="ml-auto mr-0 w-max -my-2">
			<ThemeSelector />
		</div>
		<h2 class="w-max not-lg:mr-auto ml-auto my-4! lg:px-4">
			<a href="/" class="pretty-link text-grv-fg0! hover:text-grv-fg4! focus:text-grv-fg4! p-0! font-bold!">
				apetbrz.dev
			</a><a href="/{page.url.pathname.split("/")[1]}" class="pretty-link p-0! font-bold!">
				/{page.url.pathname.split("/")[1]}
			</a>
		</h2>
		<div class="flex gap-2 lg:flex-col not-lg:justify-center mx-auto px-4">
			{@render link("home", "/")}
			{@render link("projects")}
			{@render link("blog")}
		</div>
	</aside>
	<main class="h-min max-h-full max-w-screen not-lg:pt-8 lg:max-h-full lg:w-[60vw] lg:overflow-y-scroll overscroll-none">
		<div class="max-w-max not-lg:mx-auto lg:mx-0 lg:px-4">
			{@render children()}
		</div>
	</main>
</div>

<style lang="postcss">
@import '../app.css';
@reference "tailwindcss";
:root {
	--default-transition-duration: 300ms;
}
</style>
