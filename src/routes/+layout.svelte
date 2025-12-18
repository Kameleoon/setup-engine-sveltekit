<script lang="ts">
  import '../globals.css';
  import Navigation from '$lib/components/Navigation.svelte';
  import KameleoonHead  from '$lib/integrations/Kameleoon/KameleoonHead.svelte';
  import KameleoonHydrationReady from '$lib/integrations/Kameleoon/KameleoonHydrationReady.svelte';
</script>

<KameleoonHead />

<svelte:head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin='anonymous' />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<KameleoonHydrationReady />

<div class="min-h-screen bg-background font-sans">
  <Navigation />
  <main class="container mx-auto px-4 py-8">
    <slot />
  </main>
</div>
