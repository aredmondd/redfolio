<script lang="ts">
  import type { LayoutProps } from "./$types";

  let { children }: LayoutProps = $props();
</script>

<svelte:head>
  <link href="/src/index.css" rel="stylesheet" />
</svelte:head>

{@render children()}
