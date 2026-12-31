<script lang="ts">
  import { PRESS } from '$lib/constants';
</script>

{#if PRESS.length}
  <section class="section" aria-labelledby="press-heading">
    <h2 id="press-heading" class="section-title">Press</h2>
    <ul>
      {#each PRESS as item}
        <li>
          <a href={item.url} rel="noreferrer" target="_blank">{item.outlet}</a>
          <span class="title">{item.title}</span>
        </li>
      {/each}
    </ul>
  </section>
{/if}

<style>
  /* Deliberately quiet: matches the "Past shows" heading and rows. */
  .section-title {
    color: var(--muted);
    font-size: 20px;
  }

  ul {
    list-style: none;
    margin: 0;
    padding: 0;
  }

  li {
    border-top: 1px solid var(--line);
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    padding: 12px 0;
  }

  li:last-child {
    border-bottom: 1px solid var(--line);
  }

  a {
    color: var(--fg);
    text-decoration-color: var(--muted);
    text-underline-offset: 3px;
  }

  a:hover {
    color: var(--accent);
    text-decoration-color: currentColor;
  }

  .title {
    color: var(--muted);
    font-size: 14px;
  }
</style>
