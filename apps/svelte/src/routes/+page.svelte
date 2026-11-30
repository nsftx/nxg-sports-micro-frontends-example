<script>
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { loadMicroFrontendModule } from '@nsftx/nxg-sports-micro-frontends-example-shared/integrator';

	onMount(async () => {
		const { registerRecommendedBetslipsWidget } = await loadMicroFrontendModule();
		if (!customElements.get('recommended-betslips')) registerRecommendedBetslipsWidget({});
	});
</script>

<div class="home-container">
	<header class="header">
		<h1>Welcome to NXG Sportsbook</h1>
		<p class="subtitle">Your ultimate sports destination</p>
	</header>

	<nav class="navigation">
		<button class="nav-button" on:click={() => goto(resolve('/sportsbook'))}>
			Go to Sportsbook
		</button>
	</nav>

	<main class="content">
		<recommended-betslips id="recommended-betslips"></recommended-betslips>
	</main>
</div>
