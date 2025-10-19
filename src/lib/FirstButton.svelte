<script>
  export let label = "Default";     // Text on the button
  export let color = "blue";         // Color (customizable)
  export let onClick = () => {};     // Function to call when clicked
</script>

<style>
  button {
    width: fit-content;
    background-color: var(--btn-color, #007bff);
    color: white;
    border: none;
    padding: 0.6em 1.2em;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1em;
    transition: background-color 0.2s;
  }

  button:hover {
    opacity: 0.85;
  }
</style>

<button
  style="--btn-color: {color}"
  on:click={onClick}
>
  {label}
</button>
