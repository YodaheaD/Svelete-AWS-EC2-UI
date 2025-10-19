<!-- src/routes/about/+page.svelte -->
<script>
  import FirstButton from "$lib/FirstButton.svelte";
    import APIButton from "$lib/API-Button.svelte";
  function handleClick() {
    alert("Button clicked!");
  }
</script>


<div class="buttons-divider">
<FirstButton label="Hello World" color="green" onClick={handleClick} />
 <APIButton /></div>

<!-- Uses default props -->
<style>
  .buttons-divider {
    /** Flex flex-col */
    /** w-fit*/
    width: fit-content;
    flex-direction: column;
    display: flex;
    gap: 1rem;
    
  }
</style>