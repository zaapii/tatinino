<script setup lang="ts">
const route = useRoute()
const canonicalPath = computed(() => `${route.path.replace(/\/+$/, '')}/`)
useHead({
  link: [{ rel: 'canonical', href: computed(() => `https://tatirestagno.com.ar${canonicalPath.value}`) }],
  script: [{
    type: 'application/ld+json',
    innerHTML: JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'WebSite',
      name: 'Tati Restagno',
      url: 'https://tatirestagno.com.ar/',
      inLanguage: 'es-AR',
      description: 'Mapa del Agua y Presupuesto Abierto de la ciudad de Santa Fe.',
    }),
  }],
})
useSeoMeta({ ogUrl: computed(() => `https://tatirestagno.com.ar${canonicalPath.value}`) })
</script>

<template>
  <NuxtRouteAnnouncer />
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
