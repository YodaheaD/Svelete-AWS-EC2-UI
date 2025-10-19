<script lang="ts">
  import favicon from "$lib/assets/favicon.svg";
  import Nav from "$lib/Nav.svelte";
  let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<!-- Main content container -->
<div class="layout-padding">
  <h1>Svelte App</h1>
  <div class="navPadder"><Nav /></div>

  <!-- Main content area -->
  <div class="childrenPadder">
    {@render children?.()}
  </div>
</div>

<!-- Footer outside the padded container -->
<footer class="footer">
  <div class="footer-text">
	&copy; 2024 My Svelte Application
  </div>
</footer>

<style>
  /* Make the page take full viewport height */
  html, body {
    height: 100%;
    margin: 0;           /* Remove default body margin */
  }

  /* Main layout container fills remaining space */
  .layout-padding {
    font-family: sans-serif;
    padding: 0.2rem 2rem;   /* space around content */
    min-height: calc(100vh - 5rem); /* leave space for footer height */
    display: flex;
    flex-direction: column;
  }

  /* Children area grows to fill space */
  .childrenPadder {
    margin: 2rem 0;         /* top/bottom margin */
    flex-grow: 1;           /* fills remaining vertical space */
  }

  .navPadder {
    padding: 0 1rem;
  }

  /* Footer styling */
  .footer {
	font-family: sans-serif;
    padding: 1.25rem 0;          /* top and bottom padding (~5 units) */
    background-color: #cce5ff;   /* very light blue */
    color: black;                /* text color */
    text-align: left;          /* center the text */
    border-top-left-radius: 12px;
    border-top-right-radius: 12px;
    width: 100%; 
	font-size: large;                /* stretch full width */
    box-sizing: border-box;      /* include padding in width */
  }
  .footer-text{
	/** add a bit of space between the text and the edges */
    padding: 0 1rem;
  }
</style>
