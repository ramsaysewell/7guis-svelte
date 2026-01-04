<script lang="ts">
  import { page } from "$app/state";

  const pages = [
    { name: "Home", slug: "" },
    { name: "Counter", slug: "counter" },
    { name: "Temperature", slug: "temperature" },
    { name: "Flight Booker", slug: "flight-booker" },
    { name: "Timer", slug: "timer" },
    { name: "CRUD", slug: "crud" },
    { name: "Circle Drawer", slug: "circle-drawer" },
    { name: "Cells", slug: "cells" },
  ];
</script>

<nav class="sidebar-nav fill">
  <details open>
    <summary>
      <svg viewBox="0 0 20 20" fill="currentColor">
        <path d="M10 2a8 8 0 100 16 8 8 0 000-16zM5 10a5 5 0 1110 0H5z" />
      </svg>
      Challenges
    </summary>
    {#each pages.slice(1) as page_item}
      <a
        href={`/${page_item.slug}`}
        class={page_item.slug === page.url.pathname.slice(1) ? "active" : ""}>{page_item.name}</a
      >
    {/each}
  </details>
</nav>

<style>
  .active,
  .active:hover,
  .active:active {
    color: var(--orange);
  }
</style>
