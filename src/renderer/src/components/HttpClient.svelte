<script lang="ts">
  import RequestBuilder, { type RequestData } from './RequestBuilder.svelte'
  import ResponseViewer from './ResponseViewer.svelte'

  interface ResponseData {
    status: number
    statusText: string
    headers: Record<string, string>
    body: string
    time: number
    size: number
  }

  let response = $state<ResponseData | null>(null)
  let loading = $state(false)
  let method = $state('GET')
  let url = $state('https://jsonplaceholder.typicode.com/users')

  async function handleSend(req: RequestData): Promise<void> {
    if (!req.url) return

    loading = true
    response = null

    const start = Date.now()

    try {
      // Query params をURLに追加
      const urlObj = new URL(req.url)
      req.params.filter((p) => p.key).forEach((p) => urlObj.searchParams.set(p.key, p.value))

      // Headers を構築
      const headersObj: Record<string, string> = {}
      req.headers
        .filter((h) => h.key)
        .forEach((h) => {
          headersObj[h.key] = h.value
        })

      const fetchOpts: Parameters<typeof fetch>[1] = {
        method: req.method,
        headers: headersObj
      }

      // Body（GETとHEADは body なし）
      if (!['GET', 'HEAD'].includes(req.method) && req.body) {
        fetchOpts.body = req.body
      }

      const res = await fetch(urlObj.toString(), fetchOpts)
      const text = await res.text()
      const elapsed = Date.now() - start

      const respHeaders: Record<string, string> = {}
      res.headers.forEach((v, k) => {
        respHeaders[k] = v
      })

      response = {
        status: res.status,
        statusText: res.statusText,
        headers: respHeaders,
        body: text,
        time: elapsed,
        size: new TextEncoder().encode(text).length
      }
    } catch (err) {
      const elapsed = Date.now() - start
      response = {
        status: 0,
        statusText: 'Network Error',
        headers: {},
        body: err instanceof Error ? err.message : String(err),
        time: elapsed,
        size: 0
      }
    } finally {
      loading = false
    }
  }
</script>

<div class="flex w-full h-full gap-4 p-5 bg-(--background)">
  <!-- Left: Request Builder -->
  <div class="flex-1 min-w-0 flex flex-col">
    <RequestBuilder bind:method bind:url onSend={handleSend} />
  </div>

  <!-- Right: Response Viewer -->
  <div class="flex-1 min-w-0 flex flex-col">
    <ResponseViewer {response} {loading} />
  </div>
</div>
