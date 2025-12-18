<script lang="ts">
  import { onMount } from 'svelte';

  export let testId: string;

  let variant: 'A' | 'B' | null = null;

  onMount(() => {
    const key = `ab-test-${testId}`;
    const savedVariant = localStorage.getItem(key);

    if (savedVariant === 'A' || savedVariant === 'B') {
      variant = savedVariant;
    } else {
      const newVariant: 'A' | 'B' = Math.random() < 0.5 ? 'A' : 'B';
      variant = newVariant;
      localStorage.setItem(key, newVariant);
    }
  });

  function handleClick() {
    // Track conversion event
    console.log(`Conversion tracked for variant ${variant} on test ${testId}`);

    const event = {
      testId,
      variant,
      timestamp: new Date().toISOString(),
      event: 'click'
    };

    console.log('Analytics event:', event);
  }
</script>

{#if !variant}
  <!-- Skeleton -->
  <div class="animate-pulse bg-gray-200 h-12 w-48 rounded-lg mx-auto"></div>
{:else}
  <div
    class={`p-6 rounded-lg border-2 mx-auto max-w-md ${
      variant === 'A' ? 'variant-a' : 'variant-b'
    }`}
  >
    {#if variant === 'A'}
      <div>
        <h3 class="text-xl font-semibold text-blue-800 mb-3">
          Start Your Free Trial
        </h3>
        <p class="text-blue-600 mb-4">
          Get unlimited access for 30 days. No credit card required.
        </p>
        <button
          on:click={handleClick}
          class="cta-button-a px-6 py-3 rounded-lg font-semibold w-full transition-colors"
        >
          Try Free for 30 Days
        </button>
      </div>
    {:else}
      <div>
        <h3 class="text-xl font-semibold text-green-800 mb-3">
          Join 10,000+ Happy Users
        </h3>
        <p class="text-green-600 mb-4">
          See why businesses trust our platform for their growth.
        </p>
        <button
          on:click={handleClick}
          class="cta-button-b px-6 py-3 rounded-lg font-semibold w-full transition-colors"
        >
          Get Started Today
        </button>
      </div>
    {/if}

    <div class="mt-4 text-xs text-gray-500 text-center">
      Test variant: {variant} | Test ID: {testId}
    </div>
  </div>
{/if}
