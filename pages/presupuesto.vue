<script setup lang="ts">
import { ArrowLeft, ExternalLink } from 'lucide-vue-next'

definePageMeta({ layout: false })

const presupuestoUrl = 'https://fransomagliasf.github.io/presupuesto-abierto-santa-fe/'

useSeoMeta({
  title: 'Presupuesto abierto de Santa Fe',
  description: 'Explorá los ingresos y gastos del presupuesto municipal de la ciudad de Santa Fe.',
})
</script>

<template>
  <main class="flex h-dvh flex-col">
    <header class="flex items-center justify-between gap-2 border-b border-ink/10 bg-[#faf8f2] px-3 py-2 text-ink sm:grid sm:grid-cols-[1fr_auto_1fr] sm:px-6">
      <NuxtLink
        to="/"
        class="group inline-flex min-h-11 items-center gap-2 justify-self-start rounded-full bg-ink px-4 text-sm font-medium text-white transition-colors hover:bg-[#354968] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ink"
      >
        <ArrowLeft :size="18" aria-hidden="true" class="motion-safe:transition-transform motion-safe:group-hover:-translate-x-0.5" />
        Volver al inicio
      </NuxtLink>
      <h1 class="sr-only font-semibold tracking-tight sm:not-sr-only">Presupuesto Abierto</h1>
      <a
        :href="presupuestoUrl"
        target="_blank"
        rel="noopener noreferrer"
        class="inline-flex min-h-11 min-w-11 items-center justify-center gap-2 justify-self-end rounded-full text-sm font-medium hover:underline hover:underline-offset-4 focus-visible:outline-2"
      >
        <span class="sr-only md:not-sr-only">Abrir en otra pestaña</span>
        <ExternalLink :size="18" aria-hidden="true" />
      </a>
    </header>
    <iframe
      :src="presupuestoUrl"
      title="Presupuesto abierto de la ciudad de Santa Fe"
      class="min-h-0 w-full flex-1 border-0"
    />
  </main>
</template>
