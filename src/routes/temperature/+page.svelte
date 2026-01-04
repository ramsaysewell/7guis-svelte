<script lang="ts">
  let celcius = $state(30);
  let fahrenheit = $derived((celcius * 9) / 5 + 32);
  let shown_value = $state("celcius");
  let shown_state = $derived(shown_value === "celcius" ? celcius : fahrenheit);
</script>

<div class="stack">
  <div class="box fc">Temperature</div>
  <div class="layout-card fill box">
    <div class="stack">
      <input
        type="number"
        bind:value={
          () => shown_state,
          (v) => {
            if (shown_value === "celcius") {
              celcius = v;
              fahrenheit = (v * 9) / 5 + 32;
            } else {
              fahrenheit = v;
              celcius = ((v - 32) * 5) / 9;
            }
          }
        }
        class="fs-m center"
      />
      <div class="layout-readable center">
        <label>
          <input value="celcius" type="radio" bind:group={shown_value} />
          Celcius
        </label>
        <label>
          <input value="fahrenheit" type="radio" bind:group={shown_value} />
          Fahrenheit
        </label>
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
