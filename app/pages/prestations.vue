<script setup lang="ts">
const { copy } = useLanguage()

useSeoMeta({
  title: computed(() => `${copy.value.common.services} | PPI Plâtrerie Peinture`),
  description: computed(() => copy.value.services.lead),
})
useMotion()

const serviceImages = {
  platrerie: { src: '/img/presta-platrerie.jpg', width: 1254, height: 1254, ratio: '1 / 1' },
  peinture: { src: '/img/presta-peinture.jpg', width: 1536, height: 1024, ratio: '3 / 2' },
  'faux-plafonds': { src: '/img/presta-faux-plafonds.jpg', width: 1086, height: 1448, ratio: '3 / 4' },
  enduits: { src: '/img/presta-enduits.jpg', width: 1536, height: 1024, ratio: '3 / 2' },
} as const
</script>

<template>
  <div>
    <PageHero
      :kicker="copy.services.kicker"
      :lead="copy.services.lead"
    >
      <template #title>{{ copy.services.title }} <em>{{ copy.services.titleEmphasis }}</em></template>
    </PageHero>

    <section class="wrap services" style="padding-top: clamp(32px, 6vw, 96px)">
      <article v-for="service in copy.services.details" :id="service.id" :key="service.id" class="service">
        <div class="service__text">
          <p class="label" data-reveal>{{ service.kicker }}</p>
          <h2 class="title" data-reveal data-delay="0.05">
            {{ service.title[0] }} <em>{{ service.title[1] }}</em>
          </h2>
          <p v-for="paragraph in service.intro" :key="paragraph" class="service__intro" data-reveal>
            {{ paragraph }}
          </p>
          <h3 class="service__list-title" data-reveal>{{ service.listTitle }}</h3>
          <ul class="service__list" data-reveal>
            <li v-for="item in service.items" :key="item">{{ item }}</li>
          </ul>
          <p class="service__outro" data-reveal>{{ service.outro }}</p>
        </div>
        <PhotoFrame
          v-bind="serviceImages[service.id]"
          :alt="service.alt"
          class="service__image"
          zoom
        />
      </article>
    </section>

    <div style="height: clamp(48px, 8vw, 120px)" />
    <ContactBand />
  </div>
</template>
