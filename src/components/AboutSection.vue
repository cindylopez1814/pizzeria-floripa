<template>
  <section class="about" id="historia">
    <div class="about__deco-year">2018</div>

    <div class="about__layout">
      <div class="about__img-block">
        <img
          src="https://images.unsplash.com/photo-1590947132387-155cc02f3212?w=800&q=80&auto=format&fit=crop"
          alt="Forno a lenha Fornalha"
          class="about__img"
        />
        <div class="about__img-label">forno a lenha · 400°C</div>
      </div>

      <div class="about__text-block">
        <span class="about__tag">nossa história</span>
        <h2 class="about__title">
          Começou com<br />
          <em>uma receita</em><br />
          de família
        </h2>
        <p class="about__body">
          Em 2018, a Fornalha nasceu numa cozinha pequena no centro de Floripa. A ideia era simples: fazer pizza do jeito certo, com massa fermentada por 48h, ingredientes locais e forno a lenha de verdade.
        </p>
        <p class="about__body">
          Sete anos depois, continuamos do mesmo tamanho — de propósito. Porque pizza boa não escala, ela é feita.
        </p>
        <ul class="about__nums">
          <li>
            <strong>7+</strong>
            <span>anos de forno</span>
          </li>
          <li>
            <strong>48h</strong>
            <span>de fermentação</span>
          </li>
          <li>
            <strong>100%</strong>
            <span>ingredientes frescos</span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  padding: 100px 48px;
  background: var(--color-surface);
  position: relative;
  overflow: hidden;
}

.about__deco-year {
  position: absolute;
  top: -20px;
  right: -20px;
  font-family: var(--font-heading);
  font-size: clamp(8rem, 18vw, 16rem);
  font-weight: 900;
  color: rgba(242,201,76,0.04);
  line-height: 1;
  pointer-events: none;
  user-select: none;
  letter-spacing: -0.05em;
}

.about__layout {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.about__img-block {
  position: relative;
}

.about__img {
  width: 100%;
  aspect-ratio: 3 / 4;
  object-fit: cover;
  border-radius: 200px 200px 20px 20px;
  transform: rotate(-2deg);
  transition: transform 0.4s ease;
}

.about__img-block:hover .about__img {
  transform: rotate(0deg);
}

.about__img-label {
  position: absolute;
  bottom: -16px;
  right: -16px;
  background: var(--color-accent);
  color: #1c1007;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 10px 18px;
  border-radius: 100px;
  transform: rotate(3deg);
}

.about__text-block {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.about__tag {
  font-size: 0.75rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--color-primary);
}

.about__title {
  font-family: var(--font-heading);
  font-size: clamp(2.2rem, 4vw, 3.5rem);
  font-weight: 900;
  line-height: 1.1;
  color: var(--color-cream);
}

.about__title em {
  font-family: var(--font-display);
  color: var(--color-primary);
  font-style: normal;
  font-size: 0.85em;
}

.about__body {
  font-size: 0.95rem;
  color: var(--color-text-muted);
  line-height: 1.75;
}

.about__nums {
  list-style: none;
  display: flex;
  gap: 32px;
  padding-top: 16px;
  border-top: 1px solid var(--color-border);
}

.about__nums li {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.about__nums strong {
  font-family: var(--font-heading);
  font-size: 2rem;
  font-weight: 900;
  color: var(--color-accent);
  line-height: 1;
}

.about__nums span {
  font-size: 0.75rem;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

@media (max-width: 900px) {
  .about {
    padding: 80px 24px;
  }

  .about__layout {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .about__img {
    aspect-ratio: 4 / 3;
    border-radius: 100px 100px 16px 16px;
    transform: none;
  }
}
</style>
