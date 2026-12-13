---
name: criar-sites-e-web-apps
description: "Acione automaticamente quando o usuário pedir para criar, melhorar, auditar ou otimizar sites, web apps, landing pages, design systems, componentes UI, animações web, bibliotecas de interface, performance Core Web Vitals ou e-mails HTML responsivos, mesmo em pedidos simples sem citar a skill. Não acione para construir backend, APIs, bancos, auth, pagamentos ou disparo de e-mails no servidor (construir-backend-e-apis), renderização de vídeos MP4 (criar-videos-por-codigo), textos/copy sem layout (copy-de-vendas-e-conversao), ideação aberta do zero (work-brainstorm) ou auditoria massiva multi-ciclo de projeto inteiro (cyclic-worker-team)."
license: Apache-2.0
metadata:
  author: Tiagoworks
  url: https://github.com/Tiagoworks
  group: web-e-apps
  version: 2.0.0
  sources:
    - "pbakaus/impeccable (Apache-2.0)"
    - "anthropics/skills/frontend-design (Apache-2.0)"
    - "Leonxlnx/taste-skill (MIT)"
    - "VoltAgent/awesome-design-md (MIT)"
    - "Motionsites-AI/claude-skill (MIT)"
    - "OneWave-AI/claude-skills/claude-landing-composer (MIT)"
    - "2389-research/landing-page-design (MIT)"
    - "emilkowalski/skills/emil-design-eng (MIT)"
    - "emilkowalski/skills/pick-ui-library (MIT)"
    - "addyosmani/web-quality-skills/core-web-vitals (MIT)"
    - "vercel-labs/agent-skills (MIT)"
    - "Tiagoworks (e-mails HTML responsivos)"
  contextual_resources:
    - path: references/direcao-estetica-e-design-system.md
      triggers: ["design system", "paleta", "tipografia web", "design tokens", "anti-slop", "acabamento visual", "design.md", "dark mode", "interface mobile", "responsivo", "web app", "site", "botão", "botões", "dashboard", "tailwind", "css", "frontend", "site institucional"]
    - path: references/auditoria-e-polimento-ui.md
      triggers: ["auditoria ui", "polish", "polir", "distill", "bolder", "quieter", "harden", "clarify", "contraste", "acessibilidade", "a11y", "overflow", "refinar ui", "interface web", "wcag", "ui design", "layout web", "auditar dashboard", "polir dashboard"]
    - path: references/landing-pages-e-conversao.md
      triggers: ["landing page", "página de vendas", "página web", "seção hero", "hero", "botão cta", "scroll", "parallax", "sticky", "carrossel web", "carrossel ui", "layout de conversão", "vibe discovery", "hero section", "responsividade mobile"]
    - path: references/animacoes-e-microinteracoes.md
      triggers: ["microinteração", "easing", "animação spring", "cubic-bezier", "stagger", "popover", "tooltip", "modal", "drawer", "transform-origin", "reduced-motion", "motion ui", "fps animação ui", "framer motion", "animação css", "animação web", "botão animado"]
    - path: references/bibliotecas-ui-confiaveis.md
      triggers: ["biblioteca ui", "componente ui", "headless ui", "radix", "base ui", "react aria", "toast", "select", "tabela virtualizada", "drag and drop", "date picker", "datepicker", "calendário", "dropdown", "cmdk", "modal dialog", "componente react", "shadcn", "radix ui"]
    - path: references/performance-core-web-vitals.md
      triggers: ["core web vitals", "lcp", "inp", "cls", "ttfb", "layout shift", "carregamento lento", "lighthouse", "bundle", "hidratação", "velocidade web", "performance web"]
    - path: references/emails-html-responsivos.md
      triggers: ["e-mail html", "email html", "email transacional", "email responsivo", "outlook", "gmail", "apple mail", "mso", "newsletter html", "template de e-mail html", "e-mail transacional"]
    - path: templates/checklist-entrega-ui.md
      triggers: ["checklist ui", "qa visual", "pré-entrega ui"]
    - path: templates/estrutura-landing-page.md
      triggers: ["estrutura landing", "blueprint landing", "wireframe landing"]
    - path: templates/checklist-auditoria-motion.md
      triggers: ["checklist motion", "auditoria motion", "jank"]
    - path: templates/relatorio-core-web-vitals.md
      triggers: ["relatório cwv", "relatório core web vitals", "diagnóstico cwv"]
    - path: templates/email-transacional.html
      triggers: ["template email html", "esqueleto email html", "e-mail transacional"]
---

# Criação web e apps

Crie, evolua, audite e otimize sites, web apps, landing pages, design systems, microinterações, bibliotecas de UI, performance web e e-mails HTML responsivos.

## Orçamento de roteamento

- Carregue no máximo **2 referências** na fase de construção para manter foco e evitar conflito de regras.
- Carregue templates de checklist apenas na **fase de validação** (ou quando o usuário pedir auditoria ou entrega estruturada).
- Para templates de ponto de partida (`estrutura-landing-page.md` e `email-transacional.html`), carregue junto com a referência da frente correspondente.

## Roteamento sob demanda

| Frente ou necessidade | Referência principal | Template pareado |
| :--- | :--- | :--- |
| Identidade visual, tokens, breakpoints e `DESIGN.md` | `references/direcao-estetica-e-design-system.md` | `templates/checklist-entrega-ui.md` |
| Auditar, enxugar, polir, blindar ou clarear uma UI | `references/auditoria-e-polimento-ui.md` | `templates/checklist-entrega-ui.md` |
| Criar ou otimizar estrutura visual de landing page, hero e scroll | `references/landing-pages-e-conversao.md` | `templates/estrutura-landing-page.md` |
| Projetar animações, curvas, molas, popovers e drawers | `references/animacoes-e-microinteracoes.md` | `templates/checklist-auditoria-motion.md` |
| Escolher pacotes de UI e primitivas headless acessíveis | `references/bibliotecas-ui-confiaveis.md` | Sem template próprio (valide no `package.json`) |
| Diagnosticar e acelerar LCP, INP, CLS, fontes e bundle | `references/performance-core-web-vitals.md` | `templates/relatorio-core-web-vitals.md` |
| Codificar e-mail HTML (Outlook MSO, Gmail, dark mode) | `references/emails-html-responsivos.md` | `templates/email-transacional.html` |

## Exemplos de rotas compostas

1. **Nova landing page de produto SaaS:** fase de construção com `references/landing-pages-e-conversao.md` + `references/direcao-estetica-e-design-system.md` (e `templates/estrutura-landing-page.md`); fase de validação com `templates/checklist-entrega-ui.md`.
2. **Revisão de dashboard lento e com UI poluída:** fase de construção com `references/auditoria-e-polimento-ui.md` + `references/performance-core-web-vitals.md`; fase de validação com `templates/relatorio-core-web-vitals.md` ou `templates/checklist-entrega-ui.md`.
3. **Modal interativo com busca e transições em React:** fase de construção com `references/bibliotecas-ui-confiaveis.md` + `references/animacoes-e-microinteracoes.md`; fase de validação com `templates/checklist-auditoria-motion.md`.

## Fluxo de execução

1. Identifique a frente principal da tarefa e respeite o orçamento de até 2 referências na construção.
2. Antes de codificar, fixe direção estética (arquétipo, superfícies, tipografia e ação primária) e inspecione `package.json` se houver escolha de biblioteca.
3. Implemente a solução completa com estados reais (carregamento, vazio, erro e foco).
4. Na fase de validação, carregue o template de checklist ou relatório correspondente e corrija qualquer falha antes de entregar.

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
