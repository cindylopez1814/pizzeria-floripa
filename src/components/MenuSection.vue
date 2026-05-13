<template>
  <section class="menu" id="cardapio">
    <div class="menu__header">
      <span class="menu__tag">o que sai do forno</span>
      <h2 class="menu__title">
        Card<span class="menu__title-script">á</span>pio
      </h2>
    </div>

    <div class="menu__track-wrap" @mouseenter="pause" @mouseleave="resume" @wheel.prevent="onWheel">
      <button class="menu__btn menu__btn--prev" @click="prev" aria-label="Anterior">&#8592;</button>
      <button class="menu__btn menu__btn--next" @click="next" aria-label="Próximo">&#8594;</button>
      <div class="menu__track" :style="trackStyle">
        <article v-for="(item, i) in looped" :key="i" class="menu-card">
          <div class="menu-card__img-wrap">
            <img :src="item.img" :alt="item.name" loading="lazy" />
            <span v-if="item.badge" class="menu-card__badge" :style="{ background: item.badgeColor }">
              {{ item.badge }}
            </span>
          </div>
          <div class="menu-card__body">
            <h3 class="menu-card__name">{{ item.name }}</h3>
            <p class="menu-card__desc">{{ item.desc }}</p>
            <div class="menu-card__footer">
              <span class="menu-card__price">{{ item.price }}</span>
              <span class="menu-card__size">{{ item.size }}</span>
            </div>
          </div>
        </article>
      </div>
    </div>

    <div class="menu__cta">
      <p class="menu__cta-text">Cardápio completo pelo WhatsApp</p>
      <a href="https://wa.me/5548912345678" target="_blank" class="btn">Pedir agora</a>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const CARD_WIDTH = 340
const GAP = 20
const STEP = CARD_WIDTH + GAP
const SPEED = 0.6

const items = [
  {
    name: 'Margherita Clássica',
    desc: 'Molho San Marzano, mozzarella de búfala, manjericão fresco e azeite.',
    price: 'R$ 52', size: 'grande · 35cm',
    badge: 'favorita', badgeColor: '#e8382a',
    img: 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Calabresa da Ilha',
    desc: 'Calabresa defumada, cebola roxa, azeitona preta e molho artesanal.',
    price: 'R$ 58', size: 'grande · 35cm',
    badge: 'nova', badgeColor: '#f2c94c',
    img: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Quatro Queijos',
    desc: 'Mozzarella, gorgonzola, parmesão e catupiry. Finalizada com mel e nozes.',
    price: 'R$ 64', size: 'grande · 35cm',
    img: 'https://images.unsplash.com/photo-1571997478779-2adcbbe9ab2f?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Frango com Catupiry',
    desc: 'Frango desfiado temperado, catupiry cremoso e azeitona verde.',
    price: 'R$ 60', size: 'grande · 35cm',
    badge: 'hit', badgeColor: '#e8382a',
    img: 'https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Portuguesa',
    desc: 'Presunto, ovo, cebola, azeitona e pimentão com orégano generoso.',
    price: 'R$ 56', size: 'grande · 35cm',
    img: 'https://images.unsplash.com/photo-1590947132387-155cc02f3212?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Napolitana',
    desc: 'Molho de tomate, mozzarella, tomate fresco, alho e orégano.',
    price: 'R$ 54', size: 'grande · 35cm',
    badge: 'clássica', badgeColor: '#f2c94c',
    img: 'https://images.unsplash.com/photo-1528137871618-79d2761e3fd5?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Rúcula e Parma',
    desc: 'Presunto de Parma, rúcula fresca, parmesão e redução balsâmica.',
    price: 'R$ 72', size: 'grande · 35cm',
    badge: 'premium', badgeColor: '#c42e22',
    img: 'https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=500&q=80&auto=format&fit=crop'
  },
  {
    name: 'Vegana da Fornalha',
    desc: 'Molho de tomate, berinjela grelhada, abobrinha, tomate cereja e pesto.',
    price: 'R$ 58', size: 'grande · 35cm',
    badge: 'vegan', badgeColor: '#4caf50',
    img: 'https://images.unsplash.com/photo-1574071318508-1cdbab80d002?w=500&q=80&auto=format&fit=crop'
  }
]

const looped = computed(() => [...items, ...items])

const offset = ref(0)
const snapping = ref(false)
let running = true
let raf = null
const totalWidth = items.length * STEP

const trackStyle = computed(() => ({
  transform: `translateX(-${offset.value}px)`,
  transition: snapping.value ? 'transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94)' : 'none'
}))

function tick() {
  if (running && !snapping.value) {
    offset.value += SPEED
    if (offset.value >= totalWidth) offset.value -= totalWidth
  }
  raf = requestAnimationFrame(tick)
}

function snap(newOffset) {
  snapping.value = true
  running = false
  offset.value = ((newOffset % totalWidth) + totalWidth) % totalWidth
  setTimeout(() => {
    snapping.value = false
    running = true
  }, 420)
}

function next() { snap(Math.round(offset.value / STEP) * STEP + STEP) }
function prev() { snap(Math.round(offset.value / STEP) * STEP - STEP) }

function onWheel(e) {
  if (snapping.value) return
  const dir = e.deltaX !== 0 ? Math.sign(e.deltaX) : Math.sign(e.deltaY)
  snap(Math.round(offset.value / STEP) * STEP + dir * STEP)
}

function pause() { running = false }
function resume() { if (!snapping.value) running = true }

onMounted(() => { raf = requestAnimationFrame(tick) })
onUnmounted(() => { if (raf) cancelAnimationFrame(raf) })
</script>

<style scoped>
.menu {
  padding: 100px 0 80px;
  background: var(--color-bg);
  overflow: hidden;
}

.menu__header {
  padding: 0 48px;
  margin-bottom: 52px;
}

.menu__tag {
  display: block;
  font-size: 0.75rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--color-accent);
  margin-bottom: 10px;
}

.menu__title {
  font-family: var(--font-heading);
  font-size: clamp(3rem, 7vw, 6rem);
  font-weight: 900;
  line-height: 1;
  color: var(--color-cream);
}

.menu__title-script {
  font-family: var(--font-display);
  color: var(--color-primary);
  font-size: 0.9em;
}

.menu__track-wrap {
  position: relative;
  cursor: grab;
  user-select: none;
}

.menu__btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1.5px solid rgba(245,237,224,0.15);
  background: rgba(28,16,7,0.75);
  backdrop-filter: blur(8px);
  color: var(--color-cream);
  font-size: 1.2rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background var(--transition), border-color var(--transition), transform var(--transition);
}

.menu__btn--prev { left: 16px; }
.menu__btn--next { right: 16px; }

.menu__btn:hover {
  background: var(--color-primary);
  border-color: var(--color-primary);
  transform: translateY(-50%) scale(1.1);
}

.menu__track {
  display: flex;
  gap: 20px;
  padding: 12px 48px;
  will-change: transform;
}

.menu-card {
  flex: 0 0 340px;
  background: var(--color-surface);
  border-radius: 20px;
  overflow: hidden;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.menu-card:hover {
  transform: translateY(-6px) rotate(0deg);
  box-shadow: 0 20px 40px rgba(0,0,0,0.4);
}

.menu-card__img-wrap {
  position: relative;
  aspect-ratio: 4 / 3;
  overflow: hidden;
}

.menu-card__img-wrap img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.menu-card:hover .menu-card__img-wrap img {
  transform: scale(1.06);
}

.menu-card__badge {
  position: absolute;
  top: 14px;
  left: 14px;
  padding: 4px 12px;
  border-radius: 100px;
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-cream);
}

.menu-card__body {
  padding: 22px 22px 26px;
}

.menu-card__name {
  font-family: var(--font-heading);
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--color-cream);
  margin-bottom: 8px;
}

.menu-card__desc {
  font-size: 0.83rem;
  color: var(--color-text-muted);
  line-height: 1.6;
  margin-bottom: 18px;
}

.menu-card__footer {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
}

.menu-card__price {
  font-family: var(--font-heading);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--color-accent);
}

.menu-card__size {
  font-size: 0.7rem;
  color: var(--color-text-muted);
  letter-spacing: 0.06em;
}

.menu__cta {
  display: flex;
  align-items: center;
  gap: 28px;
  padding: 48px 48px 0;
}

.menu__cta-text {
  font-family: var(--font-heading);
  font-style: italic;
  font-size: 1.1rem;
  color: var(--color-text-muted);
}

.btn {
  display: inline-block;
  padding: 12px 28px;
  background: var(--color-primary);
  color: var(--color-cream);
  font-size: 0.85rem;
  font-weight: 500;
  border-radius: 100px;
  transition: background var(--transition), transform var(--transition);
  white-space: nowrap;
}

.btn:hover {
  background: var(--color-primary-dark);
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .menu__header { padding: 0 24px; }
  .menu__track { padding: 12px 24px; }
  .menu__btn { width: 40px; height: 40px; font-size: 1rem; }
  .menu-card { flex: 0 0 280px; }
  .menu__cta {
    flex-direction: column;
    align-items: flex-start;
    padding: 40px 24px 0;
  }
}
</style>
