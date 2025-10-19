<script lang="ts">
  import { page } from '$app/stores'; // SvelteKit page store
  import { derived } from 'svelte/store';

  // Derived store to get current path reactively
  const currentPath = derived(page, $page => $page.url.pathname);

  const isActive = (path: string, current: string) => current === path;
</script>

<nav class="nav">
  <a href="/" class:active={isActive('/', $currentPath)} aria-current={isActive('/', $currentPath) ? 'page' : undefined}>
    Home
  </a>
  <a href="/page1" class:active={isActive('/page1', $currentPath)} aria-current={isActive('/page1', $currentPath) ? 'page' : undefined}>
    Page 1
  </a>
</nav>

<style>
.nav {
    display: flex;
    gap: 1rem;
    padding: 0.5rem 1rem;
    font-family: sans-serif;
    background: #f8f9fb;
    border-radius: 6px;
    align-items: center;
    width: fit-content;
}

.nav a {
    color: #0366d6;
    text-decoration: none;
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
}

.nav a:hover {
    background: rgba(3, 102, 214, 0.06);
}

.nav a.active {
    font-weight: 700;
    text-decoration: underline;
    background: rgba(3, 102, 214, 0.08);
}
</style>
