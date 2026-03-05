<script lang="ts">
  interface Props {
    keyValue?: string
    value?: string
    keyPlaceholder?: string
    valuePlaceholder?: string
    onremove?: () => void
    onkeyinput?: (v: string) => void
    onvalueinput?: (v: string) => void
  }

  let {
    keyValue = $bindable(''),
    value = $bindable(''),
    keyPlaceholder = 'Key',
    valuePlaceholder = 'Value',
    onremove,
    onkeyinput,
    onvalueinput
  }: Props = $props()
</script>

<div class="flex items-center gap-2">
  <input
    bind:value={keyValue}
    placeholder={keyPlaceholder}
    oninput={() => onkeyinput?.(keyValue)}
    class="h-8 flex-1 rounded-(--radius) border border-(--border) bg-transparent px-3 text-sm text-(--foreground) placeholder:text-(--muted-foreground) focus:outline-none focus:ring-1 focus:ring-(--ring)"
  />
  <input
    bind:value
    placeholder={valuePlaceholder}
    oninput={() => onvalueinput?.(value)}
    class="h-8 flex-1 rounded-(--radius) border border-(--border) bg-transparent px-3 text-sm text-(--foreground) placeholder:text-(--muted-foreground) focus:outline-none focus:ring-1 focus:ring-(--ring)"
  />
  <button
    onclick={onremove}
    class="h-8 w-8 flex items-center justify-center rounded-(--radius) text-(--muted-foreground) hover:text-(--foreground) hover:bg-(--secondary) transition-colors cursor-pointer shrink-0"
    aria-label="Remove"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="14"
      height="14"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    >
      <path d="M18 6 6 18" /><path d="m6 6 12 12" />
    </svg>
  </button>
</div>
