<script lang="ts">
  import Card from './ui/Card.svelte'

  interface ResponseData {
    status: number
    statusText: string
    headers: Record<string, string>
    body: string
    time: number
    size: number
  }

  interface Props {
    response?: ResponseData | null
    loading?: boolean
  }

  let { response = null, loading = false }: Props = $props()

  function statusColor(status: number): string {
    if (status >= 200 && status < 300) return 'text-emerald-400 bg-emerald-400/10'
    if (status >= 300 && status < 400) return 'text-blue-400 bg-blue-400/10'
    if (status >= 400 && status < 500) return 'text-amber-400 bg-amber-400/10'
    return 'text-red-400 bg-red-400/10'
  }

  function formatJson(text: string): string {
    try {
      return JSON.stringify(JSON.parse(text), null, 2)
    } catch {
      return text
    }
  }
</script>

<Card class="h-full">
  {#snippet header()}
    <span class="text-sm font-semibold text-(--foreground)">Response</span>
    {#if response}
      <div class="flex items-center gap-3">
        <span class="text-xs font-semibold px-2 py-0.5 rounded {statusColor(response.status)}">
          {response.status}
          {response.statusText}
        </span>
        <span class="text-xs text-(--muted-foreground)">{response.time}ms</span>
        <span class="text-xs text-(--muted-foreground)">{response.size}B</span>
      </div>
    {/if}
  {/snippet}
  <div class="h-full overflow-auto p-4">
    {#if loading}
      <div class="h-full flex items-center justify-center">
        <div class="flex flex-col items-center gap-3">
          <div
            class="w-6 h-6 border-2 border-(--primary) border-t-transparent rounded-full animate-spin"
          ></div>
          <span class="text-sm text-(--muted-foreground)">Sending request...</span>
        </div>
      </div>
    {:else if response}
      <pre
        class="text-xs font-mono text-cyan-300 leading-relaxed whitespace-pre-wrap break-all">{formatJson(
          response.body
        )}</pre>
    {:else}
      <div class="h-full flex items-center justify-center">
        <div class="flex flex-col items-center gap-2 text-center">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="32"
            height="32"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
            class="text-(--muted-foreground)"
          >
            <path d="M22 12h-4l-3 9L9 3l-3 9H2" />
          </svg>
          <p class="text-sm text-(--muted-foreground)">Send a request to see the response</p>
        </div>
      </div>
    {/if}
  </div>
</Card>
