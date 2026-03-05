<script lang="ts">
  import clsx from 'clsx'

  interface Props {
    class?: string
    header?: import('svelte').Snippet
    children?: import('svelte').Snippet
  }

  let { class: className = '', header, children }: Props = $props()
</script>

<div
  class={clsx(
    'rounded-(--radius) border border-(--border) bg-(--card) flex flex-col overflow-hidden',
    className
  )}
>
  {#if header}
    <div class="border-b border-(--border) px-4 py-3 flex items-center justify-between shrink-0">
      {@render header()}
    </div>
  {/if}
  {#if children}
    <div class="flex-1 overflow-hidden">
      {@render children()}
    </div>
  {/if}
</div>
