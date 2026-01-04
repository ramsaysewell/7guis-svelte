<script lang="ts">
  let from_date = $state(new Date().toISOString().split("T")[0]);
  let to_date = $state(new Date().toISOString().split("T")[0]);
</script>

<div class="stack">
  <div class="box fc">Flight booker</div>
  <div class="layout-card fill box">
    <label for="flight-type">Book a flight</label>
    <select id="flight-type">
      <option>one-way flight</option>
      <option>return flight</option>
    </select>
    <input type="date" value={to_date} />
    <input type="date" value={from_date} />
  </div>
</div>

<style>
</style>
