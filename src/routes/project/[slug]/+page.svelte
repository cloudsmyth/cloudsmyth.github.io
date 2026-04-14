<script lang="ts">
	import { Badge } from '$lib/components/ui/badge';
	import type { PageData } from './$types';

	export let data: PageData;
</script>

<svelte:head>
	<title>{data.metadata.title} | Spencer Smith</title>
</svelte:head>

<article class="mx-auto grid w-[70%]">
	<header>
		<h1 id="title">{data.metadata.title}</h1>
		<p id="description">{data.metadata.description}</p>
		<div id="tech-stack" class="flex flex-wrap gap-1.5 mt-2">
			{#each data.metadata.tech as tech}
				<Badge variant="secondary">{tech}</Badge>
			{/each}
		</div>
	</header>

	<div class="markdown grid">
		<svelte:component this={data.content} />
	</div>
</article>

<style>
	.markdown :global(h2) {
		font-size: 1.875rem;
		font-weight: 700;
		margin-bottom: 0.5rem;
		margin-top: 1rem;
		color: var(--foreground);
	}

	.markdown :global(h3) {
		font-size: 1.5rem;
		font-weight: 600;
		margin-bottom: 0.75rem;
		color: var(--foreground);
	}

	.markdown :global(p) {
		line-height: 1.75;
		margin-bottom: 1.2rem;
		color: var(--muted-foreground);
		font-size: 1.0625rem;
	}

	.markdown :global(ul),
	.markdown :global(ol) {
		margin-bottom: 1.2rem;
		padding-left: 1.75rem;
	}

	.markdown :global(li) {
		margin-bottom: 0.5rem;
		line-height: 1.75;
		color: var(--muted-foreground);
	}

	.markdown :global(ul) {
		list-style-type: disc;
	}

	.markdown :global(strong) {
		font-weight: 600;
		color: var(--foreground);
	}

	.markdown :global(code) {
		background: var(--muted);
		color: var(--primary);
		padding: 0.125rem 0.375rem;
		border-radius: 0.25rem;
		font-size: 0.875em;
		font-family: ui-monospace, monospace;
	}
</style>
