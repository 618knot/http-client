<script lang="ts">
  interface Props {
    value?: string
    options?: { label: string; value: string }[]
    disabled?: boolean
    class?: string
    onchange?: (val: string) => void
  }

  const HTTP_METHODS = [
    { label: 'GET', value: 'GET' },
    { label: 'POST', value: 'POST' },
    { label: 'PUT', value: 'PUT' },
    { label: 'PATCH', value: 'PATCH' },
    { label: 'DELETE', value: 'DELETE' },
    { label: 'HEAD', value: 'HEAD' },
    { label: 'OPTIONS', value: 'OPTIONS' }
  ]

  let {
    value = $bindable('GET'),
    options = HTTP_METHODS,
    disabled = false,
    class: className = '',
    onchange
  }: Props = $props()

  const methodColor: Record<string, string> = {
    GET: 'text-emerald-400',
    POST: 'text-blue-400',
    PUT: 'text-amber-400',
    PATCH: 'text-orange-400',
    DELETE: 'text-red-400',
    HEAD: 'text-purple-400',
    OPTIONS: 'text-cyan-400'
  }

  function handleChange(e: Event): void {
    const v = (e.target as HTMLSelectElement).value
    value = v
    onchange?.(v)
  }
</script>

<select
  bind:value
  {disabled}
  onchange={handleChange}
  class="h-9 rounded-(--radius) border border-(--border) bg-(--secondary) px-3 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-(--ring) cursor-pointer disabled:opacity-50 {methodColor[
    value
  ] ?? 'text-(--foreground)'} {className}"
>
  {#each options as opt (opt.value)}
    <option value={opt.value}>{opt.label}</option>
  {/each}
</select>
