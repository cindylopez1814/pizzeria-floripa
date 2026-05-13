<template>
  <section class="contact" id="contato">
    <div class="contact__inner">
      <div class="contact__deco">🍕</div>
      <span class="contact__tag">bora pedir?</span>
      <h2 class="contact__title">
        A pizza tá<br />
        <em>saindo do forno</em>
      </h2>
      <p class="contact__sub">Peça pelo WhatsApp e retire ou aguarde a entrega. Sem aplicativo, sem taxa extra.</p>
      <a href="https://wa.me/5548912345678" target="_blank" class="contact__btn">
        Fazer pedido agora
      </a>
    </div>
  </section>

  <footer class="footer">
    <div class="footer__inner">
      <span class="footer__brand">Fornalha Pizza</span>
      <span class="footer__copy">© 2025 Fornalha Pizza · Florianópolis, SC</span>
      <span class="footer__tagline">Feito com fogo e amor</span>
    </div>
    <div class="footer__built">
      <span class="footer__built-text">BUILT BY <a href="https://calolab.com.br" target="_blank" rel="noopener" class="footer__built-link">CALO LAB</a></span>
    </div>
  </footer>
</template>

<style scoped>
.contact {
  padding: 120px 48px;
  background: var(--color-primary);
  position: relative;
  overflow: hidden;
  text-align: center;
}

.contact__deco {
  position: absolute;
  font-size: clamp(12rem, 30vw, 24rem);
  opacity: 0.06;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(-15deg);
  pointer-events: none;
  user-select: none;
  line-height: 1;
}

.contact__inner {
  position: relative;
  z-index: 1;
  max-width: 700px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.contact__tag {
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: rgba(245,237,224,0.6);
}

.contact__title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 7vw, 5.5rem);
  font-weight: 900;
  line-height: 1;
  color: var(--color-cream);
}

.contact__title em {
  font-family: var(--font-display);
  font-style: normal;
  color: var(--color-accent);
  font-size: 0.8em;
}

.contact__sub {
  font-size: 1rem;
  color: rgba(245,237,224,0.65);
  line-height: 1.7;
  font-weight: 300;
  max-width: 480px;
}

.contact__btn {
  display: inline-block;
  padding: 16px 44px;
  background: var(--color-cream);
  color: var(--color-primary);
  font-size: 0.9rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  border-radius: 100px;
  margin-top: 8px;
  transition: background var(--transition), transform var(--transition);
}

.contact__btn:hover {
  background: var(--color-accent);
  color: #1c1007;
  transform: translateY(-3px);
}

/* footer */
.footer {
  background: #120b04;
  border-top: 1px solid rgba(255,255,255,0.05);
}

.footer__inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 32px 48px;
  display: flex;
  align-items: center;
  gap: 32px;
  flex-wrap: wrap;
}

.footer__brand {
  font-family: var(--font-display);
  font-size: 1rem;
  color: var(--color-accent);
}

.footer__copy {
  font-size: 0.82rem;
  color: var(--color-text-muted);
  flex: 1;
  text-align: center;
}

.footer__tagline {
  font-size: 0.82rem;
  color: var(--color-text-muted);
  font-style: italic;
}

.footer__built {
  border-top: 1px solid rgba(255,255,255,0.04);
  text-align: center;
  padding: 12px 48px;
}

.footer__built-text {
  font-family: 'Courier New', monospace;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 2px;
  color: rgba(245,237,224,0.15);
  text-transform: uppercase;
}

.footer__built-link {
  font-family: 'Courier New', monospace;
  color: rgba(245,237,224,0.15);
  text-decoration: none;
  transition: color var(--transition);
}

.footer__built-link:hover {
  color: var(--color-accent);
}

@media (max-width: 768px) {
  .contact {
    padding: 80px 24px;
  }

  .footer__inner {
    flex-direction: column;
    text-align: center;
    padding: 28px 24px;
    gap: 10px;
  }

  .footer__copy { text-align: center; }
  .footer__built { padding: 12px 24px; }
}
</style>
