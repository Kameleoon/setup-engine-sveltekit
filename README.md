# Kameleoon + SvelteKit Integration Guide

This project includes a production-ready integration of the Kameleoon engine with SvelteKit, designed for SSR, hydration safety, no flicker, and lazy engine loading.

## Features

- **Anti-flicker protection on SSR**
- **Hydration-aware script execution**
- **Asynchronous engine loading**
- **Fallback timeout for reliability**
- **No blocking scripts**
- Works with **SvelteKit layouts, SSR, and client-side routing**

## File Structure

```
src/
└─ lib/
  └─ integrations/
    └─ Kameleoon/
      ├─ kameleoon.d.ts              # Global window typings
      ├─ KameleoonHead.svelte        # SSR <head> integration (anti-flicker + preload)
      ├─ KameleoonHydrationReady.svelte # Client bootstrap (after hydration)
      ├─ sitecode.ts                # Kameleoon engine URL

```

## Setup

### 1️⃣ Copy integration folder

`lib/integrations/Kameleoon/`

### 2️⃣ Configure site code

Open:
`lib/integrations/Kameleoon/sitecode.ts`

Replace SITECODE with your actual site code:

## Usage

Add the integration to the root `+layout.svelte`

```ts
<script lang="ts">
  import KameleoonHead from '$lib/integrations/Kameleoon/KameleoonHead.svelte';
  import KameleoonHydrationReady from '$lib/integrations/Kameleoon/KameleoonHydrationReady.svelte';
</script>

<!-- SSR head injection -->
<KameleoonHead />

<!-- Optional: other head tags -->
<svelte:head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
</svelte:head>

<!-- Client bootstrap after hydration -->
<KameleoonHydrationReady />

<slot />

```
