<script lang="ts">
	import * as Card from '$lib/components/ui/card/index.ts';
	import { Badge } from '$lib/components/ui/badge';
	import Button from './ui/button/button.svelte';
	import { ChevronRight } from 'lucide-svelte';

	export let slug: string;
	export let title: string;
	export let description: string;
	export let brief: string;
	export let tech: string[];
	export let caseStudy: boolean;

	const HREF = '/project/' + slug;
</script>

<Card.Root class="grid grid-rows-3">
	<Card.Header>
		<Card.Title>{title}</Card.Title>
		<Card.Description>{description}</Card.Description>
	</Card.Header>
	<Card.Content>
		<p>{brief}</p>
		{#if caseStudy}
			<Button href={HREF} class="mt-4">Read Case Study <ChevronRight /></Button>
		{/if}
	</Card.Content>
	<Card.Footer class="flex flex-wrap gap-1.5 self-end">
		{#each tech as tag}
			<Badge variant="secondary">{tag}</Badge>
		{/each}
	</Card.Footer>
</Card.Root>
