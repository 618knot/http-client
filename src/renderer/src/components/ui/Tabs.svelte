<script lang="ts">
  interface Props {
    tabs: { label: string; value: string }[]
    active?: string
    onchange?: (tab: string) => void
  }

  let { tabs, active = $bindable(tabs[0]?.value ?? ''), onchange }: Props = $props()

  function select(tab: string): void {
    active = tab
    onchange?.(tab)
  }
</script>

<div class="inline-flex items-center rounded-(--radius) bg-(--secondary) p-1 gap-1">
  {#each tabs as tab (tab.value)}
    <button
      class="px-3 py-1.5 text-sm font-medium rounded-sm transition-colors cursor-pointer {active ===
      tab.value
        ? 'bg-(--card) text-(--foreground) shadow-sm'
        : 'text-(--muted-foreground) hover:text-(--foreground)'}"
      onclick={() => select(tab.value)}
    >
      {tab.label}
    </button>
  {/each}
</div>
