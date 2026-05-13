<template>
  <section class="hero">
    <img
      class="hero__bg"
      src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=1600&q=80&auto=format&fit=crop"
      alt="Fornalha Pizza"
    />
    <div class="hero__overlay"></div>

    <nav class="hero__nav">
      <span class="hero__logo">Fornalha</span>
      <ul class="hero__menu">
        <li><a href="#cardapio">Cardápio</a></li>
        <li><a href="#historia">A gente</a></li>
        <li><a href="#galeria">Galeria</a></li>
        <li><a href="#localizacao" class="hero__menu-cta">Pedir agora</a></li>
      </ul>
    </nav>

    <div class="hero__content">
      <p class="hero__eyebrow">— Desde 2018 em Floripa</p>
      <h1 class="hero__title">
        <span class="hero__title-big">Pizza</span>
        <span class="hero__title-script">de verdade</span>
        <span class="hero__title-sub">feita no forno a lenha</span>
      </h1>
      <div class="hero__actions">
        <a href="https://wa.me/5548912345678" target="_blank" class="btn btn--primary">
          Pedir pelo WhatsApp
        </a>
        <a href="#cardapio" class="btn btn--ghost">Ver cardápio</a>
      </div>
    </div>

    <div class="hero__badge">
      <span>🍕 Massa<br />artesanal</span>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.hero__overlay {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(135deg, rgba(28,16,7,0.92) 0%, rgba(28,16,7,0.5) 60%, rgba(28,16,7,0.2) 100%);
}

.hero__nav {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 28px 48px;
}

.hero__logo {
  font-family: var(--font-display);
  font-size: 1.8rem;
  color: var(--color-accent);
  letter-spacing: -0.01em;
}

.hero__menu {
  list-style: none;
  display: flex;
  gap: 36px;
  align-items: center;
}

.hero__menu a {
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--color-cream);
  opacity: 0.75;
  transition: opacity var(--transition);
}

.hero__menu a:hover { opacity: 1; }

.hero__menu-cta {
  background: var(--color-primary);
  color: var(--color-cream) !important;
  opacity: 1 !important;
  padding: 8px 20px;
  border-radius: 100px;
}

.hero__content {
  position: relative;
  z-index: 2;
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 0 48px 80px;
  max-width: 100%;
}

.hero__eyebrow {
  font-size: 0.82rem;
  color: var(--color-accent);
  letter-spacing: 0.08em;
  margin-bottom: 20px;
  font-weight: 300;
}

.hero__title {
  display: flex;
  flex-direction: column;
  gap: 0;
  margin-bottom: 40px;
}

.hero__title-big {
  font-family: var(--font-heading);
  font-size: clamp(5rem, 13vw, 11rem);
  font-weight: 900;
  line-height: 0.9;
  color: var(--color-cream);
  letter-spacing: -0.02em;
}

.hero__title-script {
  font-family: var(--font-display);
  font-size: clamp(2rem, 5vw, 4rem);
  color: var(--color-primary);
  line-height: 1.3;
  transform: rotate(-1.5deg);
  display: inline-block;
}

.hero__title-sub {
  font-family: var(--font-body);
  font-size: clamp(0.9rem, 1.5vw, 1.1rem);
  color: rgba(245,237,224,0.55);
  font-weight: 300;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-top: 12px;
}

.hero__actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  padding: 14px 30px;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.04em;
  border-radius: 100px;
  transition: background var(--transition), color var(--transition), transform var(--transition);
  cursor: pointer;
}

.btn--primary {
  background: var(--color-primary);
  color: var(--color-cream);
}

.btn--primary:hover {
  background: var(--color-primary-dark);
  transform: translateY(-2px);
}

.btn--ghost {
  border: 1.5px solid rgba(245,237,224,0.3);
  color: var(--color-cream);
}

.btn--ghost:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

.hero__badge {
  position: absolute;
  bottom: 60px;
  right: 60px;
  z-index: 2;
  width: 96px;
  height: 96px;
  background: var(--color-accent);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-size: 0.72rem;
  font-weight: 700;
  color: #1c1007;
  line-height: 1.3;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  transform: rotate(12deg);
  animation: badgeSpin 12s linear infinite;
}

@keyframes badgeSpin {
  to { transform: rotate(372deg); }
}

@media (max-width: 768px) {
  .hero__nav { padding: 20px 24px; }
  .hero__menu { display: none; }
  .hero__content { padding: 0 24px 60px; }
  .hero__badge { bottom: 24px; right: 24px; width: 76px; height: 76px; }
}
</style>
