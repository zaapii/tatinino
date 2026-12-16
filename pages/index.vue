<script setup lang="ts">
import { ArrowUpRight, MapPin } from 'lucide-vue-next'

definePageMeta({ layout: false })

useSeoMeta({
  title: 'Conocé nuestras iniciativas',
  description: 'Consultá el riesgo hídrico de tu barrio y explorá cómo se distribuye el presupuesto de la ciudad de Santa Fe.',
  ogTitle: 'Conocé nuestras iniciativas | Tati Restagno',
})

const projects = [
  {
    path: '/mapa',
    image: '/figma/header-map.png',
    title: 'Mapa del Agua',
    description: 'Consultá los niveles de los ríos y el riesgo hídrico de tu barrio.',
  },
  {
    path: '/presupuesto',
    image: '/inicio/presupuesto.webp',
    title: 'Presupuesto Abierto',
    description: 'Descubrí de dónde vienen y en qué se gastan los recursos de la ciudad.',
  },
]
</script>

<template>
  <div class="home">
    <header>
      <img src="/inicio/tati.svg" alt="Tati Restagno" width="110" height="62">
      <span><MapPin :size="18" aria-hidden="true" />Santa Fe, Argentina</span>
    </header>
    <main>
      <h1>Conocé nuestras <span>iniciativas<svg aria-hidden="true" viewBox="0 0 300 20"><path d="M3 16Q100 -7 294 9Q305 13 294 14Q153 8 6 20Z" fill="#2475c9"/></svg></span></h1>
      <nav aria-label="Herramientas de la ciudad">
        <NuxtLink v-for="project in projects" :key="project.path" :to="project.path">
          <div class="cover">
            <img :src="project.image" alt="" :class="{ signs: project.path === '/presupuesto' }">
          </div>
          <div class="copy">
            <h2>{{ project.title }}</h2>
            <p>{{ project.description }}</p>
            <span class="arrow"><ArrowUpRight :size="26" aria-hidden="true" /></span>
          </div>
        </NuxtLink>
      </nav>
    </main>
  </div>
</template>

<style scoped>
.home { min-height: 100dvh; background: #faf8f2; color: #192e51; padding: 0 5% 5rem; }
header, main { max-width: 1120px; margin: auto; }
header { display: flex; align-items: center; justify-content: space-between; padding: 22px 0; border-bottom: 1px solid #192e5126; }
header span { display: flex; align-items: center; gap: 7px; font-size: 14px; font-weight: 500; }
h1 { margin: clamp(36px, 6vh, 80px) 0; text-align: center; font-size: clamp(38px, 6vw, 80px); line-height: 1.12; font-weight: 700; letter-spacing: -.065em; }
h1 span { position: relative; white-space: nowrap; }
h1 svg { position: absolute; width: 100%; bottom: -5%; left: 0; }
nav { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: clamp(18px, 2.4vw, 32px); }
a { display: block; background: white; border-radius: 26px; overflow: hidden; box-shadow: 0 8px 26px #192e510c, 0 0 0 1px #192e5110; }
.cover { aspect-ratio: 1.75; overflow: hidden; }
.cover img { width: 100%; height: 100%; object-fit: cover; }
/* El cartel ocupa el sector izquierdo del banner original. */
.cover .signs { width: 161%; max-width: none; margin-left: -3%; object-position: center 30%; }
.copy { position: relative; padding: 26px 30px 32px; }
h2 { font-size: clamp(23px, 2.55vw, 34px); line-height: 1.2; font-weight: 700; letter-spacing: -.05em; padding-right: 52px; }
p { margin-top: 10px; max-width: 39ch; font-size: 16px; line-height: 1.48; color: #495872; }
.arrow { position: absolute; right: 26px; top: 24px; border-radius: 50%; background: #192e51; color: white; padding: 10px; }
a:focus-visible { outline: 3px solid #116baf; outline-offset: 5px; }
@media (prefers-reduced-motion: no-preference) {
  a, .arrow { transition: transform .22s ease; }
  a:hover { transform: translateY(-5px); }
  a:hover .arrow { transform: rotate(45deg); }
}
@media (max-width: 960px) {
  .copy { padding: 18px 20px 22px; }
  .arrow { right: 16px; top: 14px; padding: 6px; }
  p { font-size: 14px; }
}
@media (max-width: 740px) {
  .home { padding-bottom: 28px; }
  header { padding: 14px 0; }
  header img { width: 82px; }
  header span { font-size: 12px; }
  h1 { margin: 28px 0 32px; font-size: min(10vw, 48px); text-wrap: balance; }
  nav { grid-template-columns: 1fr; max-width: 480px; margin: auto; }
  a { border-radius: 18px; }
  p { margin-top: 8px; }
}
</style>
