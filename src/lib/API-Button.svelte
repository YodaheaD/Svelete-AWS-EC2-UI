<!-- <script>
  // Importing Svelte's lifecycle functions if needed (not strictly needed here, but good habit)
  import { onMount } from 'svelte';

  // Exported prop for the API URL, so it can be changed when using the component
  export let URL_Link = 'http://MyApp-ALB-1798463926.us-east-2.elb.amazonaws.com';

  // State variable for the message displayed to the user
  let message = "No message"; // Default message before any API call

  // State variable to indicate whether the request is in progress
  let loading = false;

  // Function that triggers when the button is clicked
  async function fetchMessage() {
    loading = true; // Set loading to true so UI can show "Loading..." or disable the button
    try {
      // Make a GET request to the URL
      const res = await fetch(URL_Link);

      // Check if the response was successful (status 200-299)
      if (!res.ok) {
        // If not successful, display the HTTP status code
        message = `Error: ${res.status}`;
      } else {
        // Parse the JSON response
        const data = await res.json();

        // Set message from the response, or a fallback if the response has no message
        message = data.message || "No message in response";
      }
    } catch (err) {
      // If the request fails completely (e.g., network error), display the error message
      const errMsg = err instanceof Error ? err.message : String(err);
      message = `Error: ${errMsg}`;
    } finally {
      // No matter success or failure, loading is done
      loading = false;
    }
  }
</script>
<style>
    .row {
        display: flex;
        align-items: center;
        gap: 0.75rem;
    }

    /* Style for the button itself */
    button {
        background-color: #0366d6; /* Main color */
        color: white;              /* Text color */
        border: none;              /* Remove default border */
        padding: 0.5em 1em;        /* Space inside button */
        border-radius: 6px;        /* Rounded corners */
        cursor: pointer;           /* Show pointer on hover */
        font-size: 1em;            /* Default font size */
        transition: opacity 0.2s;  /* Smooth hover effect */
    }

    button:disabled {
        opacity: 0.6;
        cursor: not-allowed;
    }

    /* Hover effect for the button */
    button:hover:enabled {
        opacity: 0.85; /* Slight transparency on hover */
    }

    /* Style for the message displayed next to the button */
    .message {
        margin: 0;                /* Reset default margin for inline layout */
        font-family: sans-serif;  /* Use a clean, readable font */
    }
</style>

<div class="row">
    
    <button on:click={fetchMessage} disabled={loading}>
        {#if loading}
            Loading...
        {:else}
            Fetch Message
        {/if}
    </button>

     <div class="message">{message}</div>
</div> -->

<script>
  // Exported prop for the API URL
  export let URL_Link = 'http://MyApp-ALB-1798463926.us-east-2.elb.amazonaws.com';

  // State variables
  let message = "No message"; // Default message
  let loading = false;        // Loading state
  let fetched = false;        // Whether a request has been made

  // Function to fetch message
  async function fetchMessage() {
    loading = true;
    try {
      const res = await fetch(URL_Link);
      if (!res.ok) {
        message = `Error: ${res.status}`;
      } else {
        const data = await res.json();
        message = data.message || "No message in response";
      }
    } catch (err) {
      const errMsg = err instanceof Error ? err.message : String(err);
      message = `Error: ${errMsg}`;
    } finally {
      loading = false;
      fetched = true; // Mark that the request has completed
    }
  }

  // Function to reset button and message
  function clearMessage() {
    message = "None";
    fetched = false; // Go back to initial state
  }
</script>

<style>
  button {
    width: fit-content;
     color: white;
    border: none;
    padding: 0.5em 1em;
    border-radius: 6px;
    cursor: pointer;
    font-size: 1.2rem;
    transition: opacity 0.2s, background-color 0.2s;
  }

  /* Initial fetch button color */
  .fetch {
    background-color: #0366d6;
  }

  /* Clear button color */
  .clear {
    background-color: #d9534f; /* Red */
  }

  button:hover {
    opacity: 0.85;
  }

  .message {
    margin-top: 0.5rem;
    font-family: sans-serif;
  }
</style>

<!-- Button changes based on fetched state -->
<button
  class={fetched ? 'clear' : 'fetch'}
  on:click={fetched ? clearMessage : fetchMessage}
  disabled={loading}
>
  {#if loading}Loading...{/if}
  {#if !loading} {fetched ? 'Clear' : 'Fetch Message'}{/if}
</button>

<div class="message"> Message: {message}</div>

