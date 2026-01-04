<script lang="ts">
  let count = $state(0);
</script>

<div class="stack">
  <div class="box fc">Counter</div>
  <div class="layout-card fill box">
    <div class="stack">
      <p class="fs-m center">{count}</p>
      <div class="layout-readable center">
        <button onclick={() => count--}>-</button>
        <button onclick={() => (count = 0)}>reset</button>
        <button onclick={() => count++}>+</button>
      </div>
    </div>
  </div>
</div>

<style>
  .center {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    height: 100%;
  }
</style>
