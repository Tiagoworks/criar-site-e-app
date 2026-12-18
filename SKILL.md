---
name: criar-sites-e-web-apps
description: "Skill Agent Criar Sites e Web Apps: projeta, constrói e lapida sites, web apps, landing pages, design systems, animações, Core Web Vitals e e-mails HTML responsivos com direção visual autoral. Otimizada para economia de janela de contexto (carregamento progressivo). Não use para backend/APIs (construir-backend-e-apis), vídeos MP4 (criar-videos-por-codigo) nem copy sem layout."
---
# Criação web e apps

Crie, evolua, audite e otimize sites, web apps, landing pages, design systems, microinterações, bibliotecas de UI, performance web e e-mails HTML responsivos.

## Carregamento progressivo e autônomo

- **Início enxuto:** comece carregando **1 ou 2 referências** centrais da frente principal para manter foco no arranque.
- **Expansão autônoma no meio do trabalho:** não existe teto fixo de 2 referências. Use o mapa de conteúdo abaixo para saber exatamente o que cada arquivo entrega e carregue novas referências sob demanda assim que o trabalho encostar em qualquer tema listado.
- **Disciplina contra ruído:** não despeje todas as referências de uma vez sem motivo; puxe apenas os arquivos que realmente serão aplicados na etapa atual.
- **Templates:** carregue `templates/estrutura-landing-page.md` junto com a referência de landing page; carregue checklists e relatórios na **fase de validação** (ou quando o usuário pedir auditoria ou entrega estruturada).

## Mapa de referências (quando abrir e o que tem dentro)

| Gatilho no trabalho | Referência | O que você encontra lá dentro | Template pareado |
| :--- | :--- | :--- | :--- |
| Identidade visual, paleta, tipografia, layout responsivo ou `DESIGN.md` | `references/direcao-estetica-e-design-system.md` | 3 dials numéricos (`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY`), breakpoints (`<640` a `>=1280px`), medida `60ch a 72ch`, `@container` + `subgrid`, 5 regras anti-slop e tabela completa de tokens `--surface-*`/`--text-*`/`--border-*` em claro e escuro (`oklch`/`rgba`). | `templates/checklist-entrega-ui.md` |
| Revisão visual, excesso de ruído, acabamento, formulários ou segurança DOM | `references/auditoria-e-polimento-ui.md` | 7 modos operacionais (`audit`, `distill`, `polish`, `bolder`, `quieter`, `harden`, `clarify`), fórmula de raios concêntricos, WCAG AA, formulários acessíveis (`label`, `aria-invalid`, `aria-describedby`, `autocomplete`, `inputmode`, foco no 1º erro), higiene DOM/XSS e formato de relatório por severidade. | `templates/checklist-entrega-ui.md` |
| Landing page, hero, vídeo de dobra, scroll ou SEO técnico | `references/landing-pages-e-conversao.md` | Vibe discovery em 4 perguntas, hero `100svh`/`100dvh`, vídeo com `poster` + `playsinline` + fallback `reduced-motion`, narrativa em 5 etapas, `overflow-x: clip` para proteger `position: sticky`, `scroll-timeline`/`IntersectionObserver` e SEO técnico (`canonical`, Open Graph, `JSON-LD`). | `templates/estrutura-landing-page.md` |
| Transições, modais, drawers, popovers, molas ou microinterações | `references/animacoes-e-microinteracoes.md` | Curvas `cubic-bezier` exatas, tabela de durações (`100` a `260 ms`), física de mola (`stiffness: 420`, `damping: 32`, `mass: 0.8`), proibição de `scale(0)`, acordeão via `grid-template-rows`, `transform-origin`, hover protegido, área de toque mobile `44px`/`48px` via `::after` e CSS de `prefers-reduced-motion`. | `templates/checklist-auditoria-motion.md` |
| Escolha de pacotes UI, modais/menus acessíveis, tabelas, datas ou toasts | `references/sub/bibliotecas-ui-confiaveis.md` | Regra `<dialog>`/`popover` nativos vs. lib, escolha única de base headless (Radix, Base UI ou React Aria), diferença `asChild` vs. `render` no `shadcn/ui`, critérios SSR/RSC/`"use client"` e matriz de 14 categorias (`sonner`, `cmdk`, `vaul`, `embla`, `@tanstack/react-virtual`, `react-day-picker`, etc.). | Validar no `package.json` |
| Lentidão, LCP/INP/CLS, fontes, imagens, bundle React/Next ou embeds | `references/sub/performance-core-web-vitals.md` | Limiares CrUX vs. Lighthouse (TBT como proxy de INP), 4 sub-partes do LCP, 3 fases do INP, regras de imagem (`fetchpriority="high"` vs. `lazy`), ordem de impacto React/Next (`Promise.all`, `<Suspense>`, `React.lazy`, `"use client"`), padrão Facade para embeds e preservação de `bfcache`. | `templates/relatorio-core-web-vitals.md` |
| Codificar e-mail HTML transacional ou responsivo | `references/sub/emails-html-responsivos.md` | Namespaces MSO 96 DPI, ghost tables `600px`, CSS inline, botão VML `<v:roundrect>`, matriz de compatibilidade (Outlook Desktop/Web, Gmail clipping `<80KB`, Apple Mail), defesa de dark mode (`[data-ogsc]`/`[data-ogsb]`) e template HTML completo pronto para uso. | Embutido na referência |

### O que tem nos templates de apoio

- `templates/estrutura-landing-page.md`: esqueleto modular de 6 blocos (briefing, nav, hero, mecanismo, diferenciais, FAQ e rodapé) para preencher antes de codar.
- `templates/checklist-entrega-ui.md`: validação final de hierarquia, tokens, contraste WCAG AA, teclado, breakpoints e estados reais.
- `templates/checklist-auditoria-motion.md`: auditoria de durações, GPU-only (`transform`/`opacity`), scroll, `<MotionConfig>` e `prefers-reduced-motion`.
- `templates/relatorio-core-web-vitals.md`: modelo estruturado com tabela Campo (CrUX) vs. Lab (Lighthouse), decomposição LCP/INP e checklist pós-otimização.

## Exemplos de rotas adaptativas

1. **Nova landing page de produto SaaS:** comece com `references/landing-pages-e-conversao.md` + `references/direcao-estetica-e-design-system.md` (+ `templates/estrutura-landing-page.md`); ao criar microinterações de hero/drawer ou otimizar mídia/LCP, carregue também `references/animacoes-e-microinteracoes.md` e/ou `references/sub/performance-core-web-vitals.md`; valide com `templates/checklist-entrega-ui.md`.
2. **Revisão de dashboard lento e com UI poluída:** comece com `references/auditoria-e-polimento-ui.md` + `references/sub/performance-core-web-vitals.md`; se precisar substituir tabela ou modal caseiro por primitiva acessível, puxe `references/sub/bibliotecas-ui-confiaveis.md`; valide com `templates/relatorio-core-web-vitals.md` ou `templates/checklist-entrega-ui.md`.
3. **Web app interativo com busca, formulário e drawer em React:** comece com `references/sub/bibliotecas-ui-confiaveis.md` + `references/animacoes-e-microinteracoes.md`; se precisar definir tokens/escala visual ou blindar formulários/XSS, puxe `references/direcao-estetica-e-design-system.md` e `references/auditoria-e-polimento-ui.md`; valide com `templates/checklist-auditoria-motion.md`.

## Execução em etapas obrigatórias

Execute toda entrega em etapas dinâmicas e enxutas compatíveis com o escopo (ex.: direção visual e tokens -> estrutura e componentes -> estados/motion -> verificação visual e performance, ou recorte proporcional para ajustes menores). Cada etapa fecha com gate binário (`PASS`/`CORRIGIR`); se qualquer etapa reprovar (ex.: contraste, overflow mobile ou regressão de LCP/INP), rode loop cirúrgico apenas na etapa em `CORRIGIR` até zerar o problema antes de avançar.

## Fluxo de execução

1. Identifique a frente principal da tarefa e carregue as 1 ou 2 referências iniciais mais relevantes pelo mapa acima.
2. Antes de codificar, fixe direção estética (arquétipo, superfícies, tipografia e ação primária) e inspecione `package.json` se houver escolha de biblioteca.
3. Durante a implementação, consulte o mapa sempre que entrar em uma nova parte (formulário, modal/animação, componente headless, mídia/LCP, SEO ou polimento) e carregue a referência correspondente antes de escrever aquele trecho.
4. Implemente a solução completa com estados reais (carregamento, vazio, erro e foco).
5. Na fase de validação, carregue o template de checklist ou relatório correspondente e corrija qualquer falha antes de entregar.

## Regras transversais de qualidade

1. **Direção visual intencional:** elimine vícios genéricos de IA (gradientes roxo/azul gratuitos, pílulas decorativas e sombras redundantes) e mantenha 1 ação primária clara por área.
2. **Acessibilidade e estados reais:** cumpra WCAG AA, navegue integralmente por teclado com `:focus-visible`, use semântica HTML correta e entregue estados de carregamento, vazio e erro recuperável.
3. **Layout fluido e estável:** garanta zero overflow horizontal em mobile, tablet e desktop e reserve espaço de mídia e skeletons para impedir saltos de layout.
4. **Motion e performance:** anime apenas propriedades de compositor (`transform` e `opacity`), respeite `prefers-reduced-motion: reduce` e proteja LCP, INP e CLS desde a base.
5. **Dependências e clientes restritos:** use no máximo 1 biblioteca headless no projeto e siga as regras específicas de tabelas MSO/CSS inline ao codificar e-mails HTML.

## Autonomia, verificação e entrega

- **Confirmação antes de instalar:** inspecione `package.json` primeiro e peça confirmação explícita do usuário antes de adicionar ou instalar novos pacotes.
- **Evidência real de verificação:** ao concluir, entregue a lista exata de arquivos criados ou alterados acompanhada da evidência real da checagem visual (viewports `360px`, `768px`, `1440px`) e de Lighthouse/CWV quando aplicável.
- **Declaração de limitação:** se não houver navegador headless, servidor local ou Lighthouse disponível no ambiente para validação visual ou de performance, declare a limitação explicitamente na entrega em vez de assumir aprovação.
