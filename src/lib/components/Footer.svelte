<script lang="ts">
	import { Github, Linkedin } from 'lucide-svelte';

	export let job;
	export let contact;
</script>

<footer class="border-t bg-background">
	<div class="mx-auto max-w-7xl px-4 py-4">
		<div class="flex items-center justify-between">
			<p class="text-sm text-muted-foreground">
				&copy; {new Date().getFullYear()} | Spencer Smith | {job.role}
			</p>
			<div class="flex items-center gap-3">
				<a
					href={contact.github}
					target="_blank"
					rel="noopener noreferrer"
					class="text-muted-foreground transition-colors hover:text-primary"
					aria-label="GitHub"
				>
					<Github class="h-5 w-5" />
				</a>
				<a
					href={contact.linkedin}
					target="_blank"
					rel="noopener noreferrer"
					class="text-muted-foreground transition-colors hover:text-primary"
					aria-label="LinkedIn"
				>
					<Linkedin class="h-5 w-5" />
				</a>
			</div>
		</div>
	</div>
</footer>
