<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';

	onMount(() => {
		// Get the current URL search parameters
		const params = new URLSearchParams(window.location.search);

		// Check if 'v' parameter exists
		if (params.has('v')) {
			// Get the value of 'v' parameter
			const videoId = params.get('v');

			// Redirect to root with 'youtube' parameter

			goto(`/chatting?youtube=${encodeURIComponent(videoId)}`);
		} else {
			// Redirect to chatting if 'v' parameter doesn't exist
			goto('/chatting');
		}
	});
</script>
