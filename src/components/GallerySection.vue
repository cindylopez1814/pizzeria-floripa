<template>
  <section class="gallery" id="galeria">
    <div class="gallery__header">
      <h2 class="gallery__title">Momentos<br /><span>da Fornalha</span></h2>
    </div>

    <div class="gallery__masonry">
      <div v-for="(img, i) in images" :key="i" class="gallery__item" :class="`gallery__item--${i + 1}`">
        <img :src="img.src" :alt="img.alt" loading="lazy" />
      </div>
    </div>
  </section>
</template>

<script setup>
const images = [
  {
    src: 'https://images.unsplash.com/photo-1528137871618-79d2761e3fd5?w=600&q=80&auto=format&fit=crop',
    alt: 'Fazendo pizza'
  },
  {
    src: 'https://images.unsplash.com/photo-1513104890138-7c749659a591?w=600&q=80&auto=format&fit=crop',
    alt: 'Pizza no forno'
  },
  {
    src: 'https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=600&q=80&auto=format&fit=crop',
    alt: 'Ambiente da pizzeria'
  },
  {
    src: 'https://images.unsplash.com/photo-1571997478779-2adcbbe9ab2f?w=600&q=80&auto=format&fit=crop',
    alt: 'Pizza quatro queijos'
  },
  {
    src: 'https://images.unsplash.com/photo-1590947132387-155cc02f3212?w=600&q=80&auto=format&fit=crop',
    alt: 'Forno a lenha'
  }
]
</script>

<style scoped>
.gallery {
  padding: 100px 48px;
  background: var(--color-bg);
  overflow: hidden;
}

.gallery__header {
  max-width: 1100px;
  margin: 0 auto 48px;
}

.gallery__title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 6vw, 5rem);
  font-weight: 900;
  color: var(--color-cream);
  line-height: 1;
}

.gallery__title span {
  font-family: var(--font-display);
  color: var(--color-primary);
  font-size: 0.75em;
}

.gallery__masonry {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  grid-template-rows: auto;
  gap: 12px;
}

.gallery__item {
  overflow: hidden;
  border-radius: 12px;
}

.gallery__item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.gallery__item:hover img {
  transform: scale(1.05);
}

.gallery__item--1 {
  grid-column: 1 / 6;
  grid-row: 1;
  height: 340px;
  transform: rotate(-1deg);
}

.gallery__item--2 {
  grid-column: 6 / 13;
  grid-row: 1;
  height: 280px;
  transform: rotate(0.8deg);
  align-self: end;
}

.gallery__item--3 {
  grid-column: 1 / 5;
  grid-row: 2;
  height: 260px;
  transform: rotate(1.2deg);
}

.gallery__item--4 {
  grid-column: 5 / 9;
  grid-row: 2;
  height: 300px;
  transform: rotate(-0.6deg);
}

.gallery__item--5 {
  grid-column: 9 / 13;
  grid-row: 2;
  height: 240px;
  transform: rotate(1deg);
  align-self: center;
}

@media (max-width: 900px) {
  .gallery {
    padding: 80px 24px;
  }

  .gallery__masonry {
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto;
  }

  .gallery__item--1,
  .gallery__item--2,
  .gallery__item--3,
  .gallery__item--4,
  .gallery__item--5 {
    grid-column: auto;
    grid-row: auto;
    height: 200px;
    transform: none;
  }

  .gallery__item--1 {
    grid-column: span 2;
    height: 240px;
  }
}
</style>
