# Checklist de auditoria de motion

## Duração, escala e ritmo

- [ ] Nenhuma animação ultrapassa `300 ms` em fluxos produtivos frequentes.
- [ ] Hover e feedback de botão ficam entre `100 ms` e `140 ms`, protegidos por `@media (hover: hover) and (pointer: fine)`.
- [ ] Popovers, dropdowns e tooltips ficam entre `140 ms` e `180 ms`, entrando de `scale(0.95)` a `scale(0.97)` + `opacity: 0` (nunca `scale(0)`).
- [ ] Modais, drawers e sheets ficam entre `200 ms` e `260 ms` (saída cerca de `20%` mais rápida).
- [ ] Acordeões usam `grid-template-rows: 0fr` para `1fr` em vez de animar `height` ou `max-height`.
- [ ] Stagger em listas usa `20 ms` a `35 ms` por item com teto total de `250 ms`.

## Performance, scroll e composição GPU

- [ ] Apenas `transform` e `opacity` são animados (zero animação de `height`, `width`, `top` ou `margin` em loop).
- [ ] Nenhum uso de `transition-all` nem `will-change: transform` espalhado em itens de lista.
- [ ] Zero `backdrop-blur` pesado em contêineres com scroll contínuo.
- [ ] Animações ligadas ao scroll usam `scroll-timeline` ou `useScroll` + `useTransform` (nunca `setState` no listener de scroll).
- [ ] Reveals de scroll usam `IntersectionObserver` com disparo único e sem bloquear a pintura do hero.

## Origem espacial, React Motion e acessibilidade

- [ ] Popovers, menus e tooltips usam `transform-origin` alinhado ao gatilho.
- [ ] `<AnimatePresence initial={false}>` evita animações indesejadas na montagem inicial.
- [ ] `<MotionConfig reducedMotion="user">` configurado na raiz em apps com Motion/Framer.
- [ ] Animações são interrompíveis sem piscar ou travar estado ao abrir e fechar rápido.
- [ ] Trocas de rótulo em botões ou badges preservam largura mínima sem reflow dos vizinhos.
- [ ] Área de toque mobile garante `44x44px` (iOS) / `48x48px` (Android) via `::after` sem deformar ícones compactos de desktop (`24px` a `32px`).
- [ ] `@media (prefers-reduced-motion: reduce)` desativa deslocamentos espaciais e substitui vídeo de hero por fallback estático.
