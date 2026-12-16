<script setup lang="ts">
import { ExternalLink } from 'lucide-vue-next'

const presupuestoUrl = 'https://fransomagliasf.github.io/presupuesto-abierto-santa-fe/'

useSeoMeta({
  title: 'Presupuesto abierto de Santa Fe',
  description: 'Explorá los ingresos y gastos del presupuesto municipal de la ciudad de Santa Fe.',
})
</script>

<template>
  <section class="flex h-[calc(100dvh-4rem)] flex-col lg:h-dvh">
    <div class="flex items-center justify-between gap-2 border-b border-slate-200 bg-white px-4 py-2 text-[#1a2741]">
      <h1 class="text-sm font-semibold">Presupuesto abierto</h1>
      <a :href="presupuestoUrl" target="_blank" rel="noopener noreferrer" class="flex items-center gap-1 text-xs underline underline-offset-2">
        Abrir en otra pestaña
        <ExternalLink :size="14" aria-hidden="true" />
      </a>
    </div>
    <iframe
      :src="presupuestoUrl"
      title="Presupuesto abierto de la ciudad de Santa Fe"
      class="min-h-0 w-full flex-1 border-0"
    />
  </section>
</template>
