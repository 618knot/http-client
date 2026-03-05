<script lang="ts">
  import Select from './ui/Select.svelte'
  import Input from './ui/Input.svelte'
  import Button from './ui/Button.svelte'
  import Tabs from './ui/Tabs.svelte'
  import Card from './ui/Card.svelte'
  import KeyValueRow from './ui/KeyValueRow.svelte'

  interface KeyValue {
    id: number
    key: string
    value: string
  }

  interface Props {
    method?: string
    url?: string
    onSend?: (req: RequestData) => void
  }

  export interface RequestData {
    method: string
    url: string
    params: KeyValue[]
    headers: KeyValue[]
    body: string
  }

  let { method = $bindable('GET'), url = $bindable(''), onSend }: Props = $props()

  let activeTab = $state('params')
  let params = $state<KeyValue[]>([{ id: 1, key: '', value: '' }])
  let headers = $state<KeyValue[]>([
    { id: 1, key: 'Content-Type', value: 'application/json' },
    { id: 2, key: 'Accept', value: 'application/json' }
  ])
  let body = $state('')
  let nextId = 3

  const TABS = [
    { label: 'Params', value: 'params' },
    { label: 'Headers', value: 'headers' },
    { label: 'Body', value: 'body' },
    { label: 'Auth', value: 'auth' }
  ]

  function addParam(): void {
    params = [...params, { id: nextId++, key: '', value: '' }]
  }

  function removeParam(id: number): void {
    params = params.filter((p) => p.id !== id)
  }

  function addHeader(): void {
    headers = [...headers, { id: nextId++, key: '', value: '' }]
  }

  function removeHeader(id: number): void {
    headers = headers.filter((h) => h.id !== id)
  }

  function handleSend(): void {
    onSend?.({ method, url, params, headers, body })
  }
</script>

<div class="flex flex-col gap-4 h-full">
  <div class="flex items-center gap-2">
    <Select bind:value={method} class="w-[120px] shrink-0" />
    <Input bind:value={url} placeholder="https://api.example.com/users" class="flex-1" />
    <Button onclick={handleSend}>Send</Button>
  </div>

  <Tabs tabs={TABS} bind:active={activeTab} />

  <div class="flex-1 min-h-0">
    {#if activeTab === 'params'}
      <Card class="h-full">
        {#snippet header()}
          <span class="text-sm font-semibold text-(--foreground)">Query Parameters</span>
          <Button variant="outline" size="sm" onclick={addParam}>+ Add</Button>
        {/snippet}
        <div class="p-4 flex flex-col gap-2 overflow-y-auto h-full">
          <div class="flex items-center gap-2 px-1">
            <span class="flex-1 text-xs text-(--muted-foreground) font-medium">Key</span>
            <span class="flex-1 text-xs text-(--muted-foreground) font-medium">Value</span>
            <span class="w-8"></span>
          </div>
          {#each params as param (param.id)}
            <KeyValueRow
              bind:keyValue={param.key}
              bind:value={param.value}
              onremove={() => removeParam(param.id)}
            />
          {/each}
        </div>
      </Card>
    {:else if activeTab === 'headers'}
      <Card class="h-full">
        {#snippet header()}
          <span class="text-sm font-semibold text-(--foreground)">Request Headers</span>
          <Button variant="outline" size="sm" onclick={addHeader}>+ Add</Button>
        {/snippet}
        <div class="p-4 flex flex-col gap-2 overflow-y-auto h-full">
          <div class="flex items-center gap-2 px-1">
            <span class="flex-1 text-xs text-(--muted-foreground) font-medium">Key</span>
            <span class="flex-1 text-xs text-(--muted-foreground) font-medium">Value</span>
            <span class="w-8"></span>
          </div>
          {#each headers as hdr (hdr.id)}
            <KeyValueRow
              bind:keyValue={hdr.key}
              bind:value={hdr.value}
              onremove={() => removeHeader(hdr.id)}
            />
          {/each}
        </div>
      </Card>
    {:else if activeTab === 'body'}
      <Card class="h-full">
        {#snippet header()}
          <span class="text-sm font-semibold text-(--foreground)">Request Body</span>
        {/snippet}
        <textarea
          bind:value={body}
          placeholder="Enter request body (JSON, XML, etc.)"
          class="w-full h-full p-4 bg-transparent text-sm font-mono text-(--foreground) placeholder:text-(--muted-foreground) resize-none focus:outline-none"
        ></textarea>
      </Card>
    {:else if activeTab === 'auth'}
      <Card class="h-full">
        {#snippet header()}
          <span class="text-sm font-semibold text-(--foreground)">Authorization</span>
        {/snippet}
        <div class="p-4 flex flex-col gap-4">
          <div class="flex flex-col gap-2">
            <label for="auth-type" class="text-xs font-medium text-(--muted-foreground)">Type</label
            >
            <select
              id="auth-type"
              class="h-9 rounded-(--radius) border border-(--border) bg-(--secondary) px-3 text-sm text-(--foreground) focus:outline-none focus:ring-2 focus:ring-(--ring)"
            >
              <option>No Auth</option>
              <option>Bearer Token</option>
              <option>Basic Auth</option>
              <option>API Key</option>
            </select>
          </div>
          <p class="text-sm text-(--muted-foreground)">
            Select an auth type to configure credentials.
          </p>
        </div>
      </Card>
    {/if}
  </div>
</div>
