<script lang="ts">
  interface Props {
    value?: string
    placeholder?: string
    disabled?: boolean
    readonly?: boolean
    class?: string
    oninput?: (e: Event) => void
    onchange?: (e: Event) => void
  }

  let {
    value = $bindable(''),
    placeholder = '',
    disabled = false,
    readonly = false,
    class: className = '',
    oninput,
    onchange
  }: Props = $props()
</script>

<input
  bind:value
  {placeholder}
  {disabled}
  {readonly}
  {oninput}
  {onchange}
  class="h-9 w-full rounded-(--radius) border border-(--border) bg-transparent px-3 text-sm text-(--foreground) placeholder:text-(--muted-foreground) focus:outline-none focus:ring-2 focus:ring-(--ring) disabled:opacity-50 {className}"
/>
