<template>
  <section class="location" id="localizacao">
    <div class="location__inner">
      <div class="location__info">
        <span class="location__tag">onde estamos</span>
        <h2 class="location__title">Vem nos<br /><em>visitar</em></h2>

        <ul class="location__list">
          <li>
            <span class="location__icon">◎</span>
            <div>
              <strong>Endereço</strong>
              <p>R. Felipe Schmidt, 456<br />Centro, Florianópolis — SC</p>
            </div>
          </li>
          <li>
            <span class="location__icon">◷</span>
            <div>
              <strong>Horários</strong>
              <p>Terça a Domingo: 18:00 – 23:30<br />Segunda: Fechado</p>
            </div>
          </li>
          <li>
            <span class="location__icon">☎</span>
            <div>
              <strong>Contato</strong>
              <p>+55 48 9 1234-5678</p>
            </div>
          </li>
        </ul>

        <a href="https://maps.google.com" target="_blank" class="location__maps-btn">
          Abrir no Maps ↗
        </a>
      </div>

      <div class="location__map">
        <iframe
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3536.8!2d-48.5480!3d-27.5950!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x952747c79f04b3c3%3A0x0!2sR.+Felipe+Schmidt%2C+Florian%C3%B3polis%2C+SC!5e0!3m2!1spt!2sbr!4v1600000000000"
          width="100%"
          height="100%"
          style="border:0;"
          allowfullscreen=""
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          title="Localização Fornalha Pizza"
        ></iframe>
      </div>
    </div>
  </section>
</template>

<style scoped>
.location {
  padding: 100px 48px;
  background: var(--color-surface);
}

.location__inner {
  max-width: 1100px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 72px;
  align-items: center;
}

.location__tag {
  display: block;
  font-size: 0.75rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--color-accent);
  margin-bottom: 12px;
}

.location__title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  font-weight: 900;
  line-height: 1;
  color: var(--color-cream);
  margin-bottom: 44px;
}

.location__title em {
  font-family: var(--font-display);
  color: var(--color-primary);
  font-style: normal;
  font-size: 0.85em;
}

.location__list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 28px;
  margin-bottom: 40px;
}

.location__list li {
  display: flex;
  gap: 18px;
  align-items: flex-start;
}

.location__icon {
  color: var(--color-accent);
  font-size: 1rem;
  margin-top: 3px;
  flex-shrink: 0;
}

.location__list strong {
  display: block;
  font-size: 0.72rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-accent);
  margin-bottom: 4px;
}

.location__list p {
  font-size: 0.9rem;
  color: var(--color-text-muted);
  line-height: 1.6;
}

.location__maps-btn {
  display: inline-block;
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: var(--color-text-muted);
  border-bottom: 1px solid var(--color-border);
  padding-bottom: 2px;
  transition: color var(--transition), border-color var(--transition);
}

.location__maps-btn:hover {
  color: var(--color-accent);
  border-color: var(--color-accent);
}

.location__map {
  height: 440px;
  border-radius: 24px;
  overflow: hidden;
  border: 1px solid var(--color-border);
}

.location__map iframe {
  width: 100%;
  height: 100%;
  filter: invert(88%) hue-rotate(180deg) saturate(0.6);
}

@media (max-width: 900px) {
  .location {
    padding: 80px 24px;
  }

  .location__inner {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .location__map {
    height: 280px;
  }
}
</style>
