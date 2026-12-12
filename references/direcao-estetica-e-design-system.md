# Direção estética e design system

<!-- Derivado de anthropics/skills/frontend-design (Apache-2.0); modificado por Tiagoworks. -->

## Calibração pelos 3 eixos (dials)

Antes de gerar código, defina valores explícitos de `1` a `10` conforme o domínio do produto:

| Eixo | Faixa `1` a `3` | Faixa `4` a `6` | Faixa `7` a `10` |
| :--- | :--- | :--- | :--- |
| `DESIGN_VARIANCE` | Utilitário e enterprise: grades regulares, previsibilidade operacional e leitura densa. | SaaS contemporâneo: assimetria controlada, camadas limpas e acento único. | Editorial e criativo: composições marcantes, tipografia display expressiva e respiro forte. |
| `MOTION_INTENSITY` | Apenas feedback GPU essencial (`opacity` e `transform`, `140` a `180 ms`). | Transições de contexto, drawers e microinterações com easing natural. | Coreografia de entrada e scroll controlada, sempre com fallback `prefers-reduced-motion`. |
| `VISUAL_DENSITY` | Apresentação editorial, páginas de produto e muito espaço negativo. | Aplicativos produtivos padrão com equilíbrio entre ação e contexto. | Cockpits técnicos, tabelas financeiras e consoles de operação contínua. |

### Exemplos rápidos de calibração

- Painel financeiro ou ERP: `DESIGN_VARIANCE=2`, `MOTION_INTENSITY=2`, `VISUAL_DENSITY=8`.
- App SaaS de produtividade: `DESIGN_VARIANCE=5`, `MOTION_INTENSITY=4`, `VISUAL_DENSITY=5`.
- Site institucional ou portfólio editorial: `DESIGN_VARIANCE=8`, `MOTION_INTENSITY=6`, `VISUAL_DENSITY=3`.

## Breakpoints, container e medida de leitura

| Faixa de viewport | Contexto de layout | Comportamento esperado |
| :--- | :--- | :--- |
| `< 640px` | Mobile | 1 coluna, padding lateral `16px`, navegação compacta ou drawer, zero overflow horizontal. |
| `640px` a `1023px` | Tablet | 2 colunas em cards, painéis laterais colapsáveis, padding lateral `24px`. |
| `1024px` a `1279px` | Desktop compacto | Grade completa de app ou sidebar fixa, padding lateral `32px`. |
| `>= 1280px` | Desktop amplo | Conteúdo centralizado com largura máxima do container entre `1200px` e `1440px`. |

- **Medida de leitura:** limite blocos de texto corrido, artigos e descrições longas a `60ch` até `72ch` (`max-w-[68ch]`) para conforto visual.
- **Responsividade estrutural:** prefira Container Queries (`@container`), `clamp()`, `min-w-0` e `flex-wrap` em vez de larguras fixas frágeis.
- **Componentes adaptáveis e alinhamento em grade:** declare `container-type: inline-size` nos wrappers de componentes reutilizáveis que mudam de layout conforme o espaço disponível, e use `display: grid; grid-template-rows: subgrid` para alinhar cabeçalhos, corpos e rodapés de cartões na mesma linha.

## Regras anti-slop de alta alavancagem

1. **Cor dominante com acento raro:** reserve a cor de marca (`--brand`) para foco, seleção ativa e CTA principal. Nunca pinte vários botões secundários com a mesma cor saturada.
2. **Sem card dentro de card sem função:** crie bordas e superfícies apenas quando separarem grupos lógicos reais. Se a separação já existe por espaçamento e tipografia, remova a caixa extra.
3. **Proibição de vícios visuais de IA:** evite gradientes roxo/azul sem motivo de marca, pílulas e badges meramente decorativos, sombras pesadas repetidas e grades simétricas sem ponto focal.
4. **Tipografia intencional e contida:** use no máximo **2 famílias tipográficas** (1 display para títulos + 1 sans/serif para corpo) mais **1 monoespaçada** para código e dados técnicos. Aplique `font-variant-numeric: tabular-nums` em tabelas, contadores, preços e KPIs.
5. **Estados reais obrigatórios:** toda tela de dados precisa cobrir carregamento (skeleton que espelha o layout real), estado vazio com próxima ação útil, erro recuperável e foco por teclado.

## Arquétipos de `DESIGN.md` e tokens

Quando o projeto precisar documentar ou padronizar o sistema visual, produza um `DESIGN.md` enxuto com 5 blocos objetivos:

### 1. Identidade e atmosfera

Defina 3 adjetivos precisos (ex.: "técnico, sereno, preciso") e liste 2 referências negativas do que a interface nunca deve parecer (ex.: "nunca parecer template roxo neon nem painel lotado de badges").

### 2. Camadas de superfície, texto e bordas

Evite `#000000` puro no tema escuro e `#FFFFFF` estourado como fundo único quando houver várias camadas. Declare tokens explícitos para superfícies, texto e bordas com transparência calibrada (`rgba` ou `oklch`):

| Token | Papel na interface | Exemplo escuro | Exemplo claro |
| :--- | :--- | :--- | :--- |
| `--surface-canvas` | Fundo principal da página | `#0E1116` | `#F5F7FA` |
| `--surface-chrome` | Sidebar, topbar e trilhos | `#131720` | `#EDF1F6` |
| `--surface-base` | Painéis e cards primários | `#181D27` | `#FFFFFF` |
| `--surface-elevated` | Hover de superfície e grupos internos | `#202634` | `#F9FAFC` |
| `--surface-overlay` | Modais, popovers e menus flutuantes | `#252C3B` | `#FFFFFF` |
| `--text-primary` | Títulos e texto principal | `oklch(0.96 0.005 260)` | `oklch(0.18 0.015 260)` |
| `--text-secondary` | Subtítulos, labels e descrições | `oklch(0.76 0.01 260)` | `oklch(0.44 0.015 260)` |
| `--text-muted` | Metadados, placeholders e timestamps | `oklch(0.68 0.01 260)` | `oklch(0.50 0.012 260)` |
| `--border-subtle` | Divisórias internas e linhas de tabela | `rgba(255, 255, 255, 0.08)` | `rgba(15, 23, 42, 0.08)` |
| `--border-default` | Contornos de cards e inputs | `rgba(255, 255, 255, 0.14)` | `rgba(15, 23, 42, 0.14)` |
| `--border-strong` | Hover de borda e controles ativos | `rgba(255, 255, 255, 0.24)` | `rgba(15, 23, 42, 0.26)` |

### 3. Semântica separada da marca

Separe cor de ação da marca (`--brand`, `--brand-hover`, `--brand-subtle`) das cores semânticas de estado (`--status-ok`, `--status-warn`, `--status-error`, `--status-info`). Nunca use vermelho de erro como cor decorativa nem verde de sucesso em botões neutros.

### 4. Escala tipográfica

Fixe no máximo 2 famílias principais + 1 monoespaçada (`tabular-nums`), com 5 níveis nominais (`display`, `heading`, `title`, `body`, `caption`), alturas de linha e pesos definidos.

### 5. Regras de composição

Documente grade base, escala de espaçamento (`4px` e `8px`), raios de borda consistentes (`6px`, `10px`, `14px`) com raios concêntricos em componentes aninhados, container máximo (`1200px` a `1440px`) e comportamento em containers estreitos (`< 480px`).
