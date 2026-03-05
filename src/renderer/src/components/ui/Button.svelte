<script lang="ts">
  import clsx from 'clsx'

  interface Props {
    variant?: 'default' | 'outline' | 'ghost' | 'destructive'
    size?: 'sm' | 'md'
    disabled?: boolean
    type?: 'button' | 'submit' | 'reset'
    onclick?: () => void
    children: import('svelte').Snippet
  }

  let {
    variant = 'default',
    size = 'md',
    disabled = false,
    type = 'button',
    onclick,
    children
  }: Props = $props()

  const baseClass =
    'inline-flex items-center justify-center gap-1.5 font-medium rounded-[var(--radius)] transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--ring)] disabled:opacity-50 disabled:pointer-events-none cursor-pointer select-none whitespace-nowrap text-sm'

  const variantClass = {
    default: 'bg-[var(--primary)] text-[var(--primary-foreground)] hover:bg-[var(--primary)]/90',
    outline:
      'border border-[var(--border)] bg-transparent text-[var(--foreground)] hover:bg-[var(--secondary)]',
    ghost: 'text-[var(--foreground)] hover:bg-[var(--secondary)]',
    destructive:
      'bg-[var(--destructive)] text-[var(--destructive-foreground)] hover:bg-[var(--destructive)]/90'
  }

  const sizeClass = {
    sm: 'h-7 px-3 text-xs',
    md: 'h-9 px-4'
  }
</script>

<button {type} {disabled} class={clsx(baseClass, variantClass[variant], sizeClass[size])} {onclick}>
  {@render children()}
</button>
