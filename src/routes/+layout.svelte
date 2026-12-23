<script lang="ts">
  import type { LayoutProps } from "./$types";
  import { page } from "$app/state";
  import { Image } from "@unpic/svelte";

  let { children }: LayoutProps = $props();
</script>

<svelte:head>
  <link href="/src/index.css" rel="stylesheet" />
</svelte:head>

{#if page.url.pathname !== "/"}
  <div class="p-4 flex gap-16">
    <div class="flex flex-col gap-2 text-black/50">
      <a href="/">
        <Image src="/redmond.jpg" alt="profile" class="h-12 w-12 mb-4" />
      </a>
      <a href="/">/</a>
      <a href="/now">/now</a>
      <a href="/photos">/photos</a>
      <a href="/writing">/writing</a>
      <a href="/colophon">/colophon</a>
    </div>
    <div class="mt-16">
      {@render children()}
    </div>
  </div>
{:else}
  {@render children()}
{/if}
