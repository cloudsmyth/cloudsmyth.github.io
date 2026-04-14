<script lang="ts">
	import DATA from '../../data/data.ts';
	import ProjectCard from '$lib/components/ProjectCard.svelte';
</script>

<svelte:head>
	<title>Projects | Spencer Smith</title>
</svelte:head>

<div class="grid place-items-center">
	<div class="grid w-[90%] grid-cols-3 gap-4">
		{#each DATA.PROJECTS as project}
			<ProjectCard
				slug={project.slug}
				title={project.title}
				description={project.description}
				tech={project.tech}
				brief={project.brief}
				caseStudy={project.caseStudy}
			/>
		{/each}
	</div>
</div>
