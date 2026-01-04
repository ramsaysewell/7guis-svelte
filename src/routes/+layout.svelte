<script lang="ts">
  import favicon from "$lib/assets/favicon.svg";
  import Menu from "$lib/menu.svelte";
  import "@drop-in/graffiti";

  let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<main class="layout-sidebar layout-readable" style:padding-top="var(--vs-l)">
  <Menu />
  <div class="fill box">
    {@render children()}
  </div>
</main>

<style>
  .box {
    place-items: center;
    height: 100%;
  }
</style>
