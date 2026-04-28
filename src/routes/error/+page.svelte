<script>
	import { goto } from '$app/navigation';
	import { onMount } from 'svelte';

	onMount(async () => {
		await goto('/');
	});
</script>

<div class="bg-white dark:bg-gray-800 min-h-screen flex items-center justify-center">
	<div class="text-center">
		<div class="text-gray-500 dark:text-gray-400 text-sm">Redirecting...</div>
	</div>
</div>
