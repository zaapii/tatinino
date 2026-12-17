<script setup lang="ts">
import { ArrowRight, MapPin, Waves, Landmark } from 'lucide-vue-next'

definePageMeta({ layout: false })

useSeoMeta({
  title: 'Mapa del Agua y Presupuesto Abierto',
  description: 'Consultá el riesgo hídrico de tu barrio y explorá cómo se distribuye el presupuesto de la ciudad de Santa Fe.',
  ogTitle: 'Mapa del Agua y Presupuesto Abierto | Tati Restagno',
})

const projects = [
  {
    path: '/mapa',
    icon: Waves, category: 'Riesgo hídrico', action: 'Explorar el mapa',
    image: '/figma/header-map.png',
    title: 'Mapa del Agua',
    description: 'Consultá los niveles de los ríos y el riesgo hídrico de tu barrio.',
  },
  {
    path: '/presupuesto',
    icon: Landmark, category: 'Finanzas públicas', action: 'Ver presupuesto',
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
      <nav aria-label="Herramientas de la ciudad">
        <NuxtLink v-for="project in projects" :key="project.path" :to="project.path">
          <div class="cover">
            <img :src="project.image" alt="" :class="{ signs: project.path === '/presupuesto' }">
          </div>
          <div class="copy">
            <span class="category">
              <component :is="project.icon" :size="22" aria-hidden="true" />
              {{ project.category }}
            </span>
            <h2>{{ project.title }}</h2>
            <p>{{ project.description }}</p>
            <span class="action">{{ project.action }} <ArrowRight :size="19" aria-hidden="true" /></span>
          </div>
        </NuxtLink>
      </nav>
    </main>
  </div>
</template>

<style scoped>
.home {
  --bar: clamp(76px, 10svh, 100px);
  --gutter: 4.5vw;
  background: #0a1c36;
  color: white;
}
header, header span, .category, .action { display: flex; align-items: center; }
header { height: var(--bar); justify-content: space-between; padding-inline: var(--gutter); }
header img { width: auto; height: 65%; filter: brightness(0) invert(1); }
header span { gap: 8px; font-weight: 500; font-size: 14px; }
header svg { color: #86d8ff; }
nav { display: flex; min-height: calc(100svh - var(--bar)); }
a {
  --base: #072f4c;
  position: relative;
  isolation: isolate;
  display: flex;
  align-items: flex-end;
  flex: 1 1 0;
  min-width: 0;
  padding: 240px var(--gutter) clamp(44px, 8svh, 110px);
  background: var(--base);
  overflow: hidden;
}
a + a { --base: #101e3b; border-left: 1px solid #ffffff50; }
.cover, a::after { position: absolute; inset: 0; z-index: -1; }
.cover { height: 78%; overflow: hidden; }
.cover img { width: 100%; height: 100%; object-fit: cover; object-position: center 30%; }
.cover .signs { mask-image: linear-gradient(black 54%, transparent); height: auto; width: 162%; max-width: none; margin-left: -3%; }
a::after {
  content: '';
  background: linear-gradient(180deg, #03385a22, #072a4833 28%, var(--base) 72%);
}
.category { gap: 10px; color: #a6e6ff; font-size: 12px; letter-spacing: .15em; text-transform: uppercase; font-weight: 600; }
h2 { font-size: min(3.32vw, 82px); line-height: 1.08; letter-spacing: -.055em; font-weight: 700; margin: 16px 0; }
p { max-width: 38ch; font-size: clamp(16px, 1.35vw, 21px); line-height: 1.5; color: #edf5ff; text-wrap: pretty; }
.action {
  margin-top: 32px;
  width: fit-content;
  border-radius: 40px;
  padding: 14px 23px;
  gap: 24px;
  color: #102443;
  font-size: 15px;
  font-weight: 600;
  background: white;
}
a:focus-visible { outline: 3px solid #83ddff; outline-offset: -5px; }
a:is(:hover, :focus-visible) .action { background: #91deff; }
@media (min-width: 901px) and (hover: hover) {
  a:is(:hover, :focus-visible) { flex-grow: 1.25; }
  .copy { width: 35vw; flex-shrink: 0; }
}
@media (prefers-reduced-motion: no-preference) {
  a { transition: flex-grow .5s cubic-bezier(.22,.7,.3,1); }
  .action { transition: background .25s; }
}
@media (max-width: 900px) {
  .home { --bar: 66px; --gutter: 6vw; }
  header span { font-size: 12px; }
  nav { flex-direction: column; }
  a { padding-block: 130px 26px; flex-basis: auto; }
  a + a { border: none; border-top: 1px solid #ffffff50; }
  .cover { height: 82%; }
  a::after { background: linear-gradient(180deg, #072a481a, #08213b29 23%, #071f3bd9 56%, var(--base) 81%); }
  .category { font-size: 10px; gap: 7px; }
  .category svg { width: 18px; }
  h2 { font-size: clamp(28px, 8.6vw, 46px); margin: 6px 0 8px; }
  p { font-size: 14px; }
  .action { margin-top: 16px; padding: 11px 18px; font-size: 13px; gap: 16px; }
}
</style>
