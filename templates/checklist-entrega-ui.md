# Checklist pré-entrega de UI

## Hierarquia, tipografia e tokens

- [ ] Ação primária da tela é identificada em menos de 3 segundos.
- [ ] Cor de marca aparece apenas em foco, seleção ativa e CTA principal (sem botões secundários competindo).
- [ ] Zero pílulas decorativas sem função, contadores duplicados, sombras redundantes ou gradientes genéricos de IA.
- [ ] Teto tipográfico respeitado (no máximo 2 famílias principais + 1 monoespaçada) e `tabular-nums` em métricas e tabelas.
- [ ] Blocos de leitura longa respeitam medida entre `60ch` e `72ch`.
- [ ] Raios concêntricos aplicados em elementos aninhados (`radius_interno = max(0, radius_externo - padding)`).
- [ ] Tokens `--surface-*`, `--text-*` e `--border-*` (`rgba` ou `oklch`) consistentes em claro e escuro.

## Contraste, semântica e acessibilidade

- [ ] Contraste WCAG AA válido em texto normal (`>= 4.5:1`), texto grande (`>= 24px` normal ou `>= 18.66px` bold com `>= 3:1`), ícones funcionais e bordas interativas (`>= 3:1`).
- [ ] Semântica correta: `<button>` para ações e `<a>` com `href` para navegação.
- [ ] Botões só com ícone possuem `aria-label` descritivo.
- [ ] Hierarquia de headings sequencial (`h1` -> `h2` -> `h3` sem pular níveis).
- [ ] Feedbacks dinâmicos e mensagens de erro usam `aria-live` adequado (`polite` ou `assertive`).
- [ ] Navegação completa por teclado (`Tab`, `Shift+Tab`, `Enter`, `Space`, `Escape`) com `:focus-visible` e retorno de foco ao gatilho ao fechar modais e popovers.
- [ ] Alvos de clique no desktop (`24px` a `32px`) e área de toque mobile (`44x44px` iOS / `48x48px` Android via `::after`) respeitados.

## Responsividade, estados reais e fluidez

- [ ] Breakpoints validados (`< 640px`, `640px a 1023px`, `1024px a 1279px`, `>= 1280px` com container máximo `1200px` a `1440px`) e zero overflow horizontal.
- [ ] Containers flex e grid usam `min-w-0` e textos longos tratados (`truncate` ou `break-words`).
- [ ] Estados completos implementados: carregando (skeleton espelho), vazio com ação útil, erro recuperável e bloqueio de duplo envio.
- [ ] Nenhum uso de `transition-all`, `will-change: transform` em listas longas ou `backdrop-blur` pesado em scroll contínuo.
- [ ] Apenas 1 biblioteca de primitivos headless em uso no projeto (sem misturar Radix, Base UI e React Aria).
