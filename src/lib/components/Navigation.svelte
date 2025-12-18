<script lang="ts">
  import { page } from '$app/stores';

  const links = [
    { href: '/', label: 'Home' },
    { href: '/landing', label: 'Landing' },
    { href: '/pricing', label: 'Pricing' },
    { href: '/features', label: 'Features' }
  ];
</script>

<nav class="bg-white shadow-lg">
  <div class="container mx-auto px-4">
    <div class="flex justify-between items-center py-4">
      <a href="/" class="text-xl font-bold text-gray-800">
        A/B Testing App
      </a>

      <div class="flex space-x-6">
        {#each links as { href, label } (href)}
          <a
            href={href}
            class={`px-3 py-2 rounded-md text-sm font-medium transition-colors ${
              $page.url.pathname === href
                ? 'bg-blue-100 text-blue-700'
                : 'text-gray-600 hover:text-gray-800 hover:bg-gray-100'
            }`}
          >
            {label}
          </a>
        {/each}
      </div>
    </div>
  </div>
</nav>
