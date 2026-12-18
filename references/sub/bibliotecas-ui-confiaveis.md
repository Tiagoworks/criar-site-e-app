# Bibliotecas de UI confiáveis

## Regra de ouro: instalar vs. escrever

- **Instale uma primitiva testada** quando o componente exigir gerenciamento complexo de foco (focus trap), navegação completa por teclado, atributos WAI-ARIA, portais, detecção de colisão na viewport ou virtualização. Exemplos: Select/Combobox, Dialog acessível, Command Palette, Drag and Drop, Tabela virtualizada e Date Picker.
- **Escreva em código próprio enxuto** quando o componente for puramente apresentacional ou simples (botão, badge, card, accordion básico, tabs simples), evitando inflar o bundle sem ganho real.

## Regra de decisão: `<dialog>` e `popover` nativos vs. biblioteca

Prefira `<dialog>` (com `showModal()`) e o atributo HTML `popover` com `top-layer` nativo do navegador para modais de confirmação, avisos e popovers simples, pois entregam empilhamento acima de qualquer `z-index`, backdrop nativo e fechamento por `Escape` sem peso extra de JS. Recorra a Radix UI, Base UI ou React Aria apenas quando precisar de composição avançada de foco, navegação por setas em menus/comboboxes, animações coordenadas de saída ou posicionamento dinâmico com detecção de colisão.

## Escolha da base headless (nunca misture duas)

Escolha **apenas uma** família de primitivos headless por projeto para manter gerenciamento de foco, portais, z-index e APIs de composição consistentes. Proíba misturar duas bibliotecas headless (por exemplo, Radix UI junto com Base UI ou React Aria) no mesmo app:

| Biblioteca headless | Quando escolher | Ponto de atenção |
| :--- | :--- | :--- |
| **`@radix-ui/react-*`** | Projetos React/Next com ecossistema amplo (ex.: shadcn/ui), pacotes granulares por componente e padrão maduro de mercado. | Verifique compatibilidade de versão com React 19 quando usar pacotes mais antigos. |
| **`@base-ui/react`** | Projetos novos que buscam primitivos modernos, leves e sem dependências legadas, com excelente controle de composição (`render` prop). | Ecossistema de receitas prontas ainda menor que o do Radix. |
| **`react-aria-components`** | Apps com exigência alta de acessibilidade, internacionalização, teclado avançado, calendários/datas e suporte consistente a touch/mobile. | Curva de aprendizado inicial um pouco maior na camada de estilização e slots. |

- **Composição em `shadcn/ui` (`components.json`):** antes de compor triggers ou botões, verifique a base configurada em `components.json`. Projetos Base UI (`base-*`) compõem com a prop `render={<Button />}`, enquanto projetos Radix (`radix-*` ou `new-york`) compõem com `asChild`. Nunca misture a sintaxe de uma base na outra.

## Critérios de aprovação antes de instalar

1. **Cheque `package.json` primeiro:** nunca proponha uma nova dependência se o projeto já tiver uma biblioteca equivalente instalada.
2. **Manutenção ativa e compatibilidade:** confirme suporte real à versão de React e TypeScript em uso.
3. **Compatibilidade SSR e RSC (`"use client"`):** em Next.js App Router e frameworks com React Server Components, confirme que o pacote funciona com SSR sem erro de hidratação e isole a diretiva `"use client"` nas folhas interativas (nunca marque layouts inteiros como cliente).
4. **Peso gzipped e tree-shaking:** verifique o custo em KB gzipped antes de instalar; exija importação granular e evite trazer bibliotecas acima de `30 KB` gzipped para resolver um único controle simples.
5. **Acessibilidade e ausência de acoplamento visual:** exija suporte nativo a WAI-ARIA, teclado e estilização livre com CSS/Tailwind.

## Matriz de bibliotecas confiáveis por categoria

| Necessidade | Opções preferenciais (headless ou leves) | O que evitar |
| :--- | :--- | :--- |
| Primitivas acessíveis (Dialog, Popover, Select, Tabs) | `@radix-ui/react-*`, `@base-ui/react` ou `react-aria-components` (apenas 1 família por projeto) | Modais caseiros sem focus trap, retorno de foco ou fechamento por `Escape` |
| Posicionamento flutuante baixo nível | `@floating-ui/react` | Cálculos manuais de `getBoundingClientRect` sem flip/shift de colisão |
| Date Picker e calendário | `react-day-picker` ou `react-aria-components` | Seletores de data manuais sem navegação por teclado e fuso/localidade |
| Input OTP (código de verificação) | `input-otp` | Sequência de inputs manuais que quebram colar (`Ctrl+V`) e backspace |
| Toasts e notificações | `sonner` | Stacks manuais sem controle de fila, pausa no hover ou swipe |
| Command Palette (`Cmd+K`) | `cmdk` | Inputs manuais sem navegação por setas, agrupamento e filtro acessível |
| Drawer e Bottom Sheet mobile | `vaul` | Overlays fixos sem física de arraste e bloqueio de scroll |
| Carrossel e slider | `embla-carousel-react` | Carrosséis pesados com dependência de CSS global rígido ou sem gesto suave |
| Drag and Drop | `@dnd-kit/core`, `@atlaskit/pragmatic-drag-and-drop` | `react-beautiful-dnd` (arquivada e sem manutenção) |
| Tabelas complexas e virtualização | `@tanstack/react-table`, `@tanstack/react-virtual` | Renderizar mais de `500` linhas diretamente no DOM sem virtualização |
| Gráficos e visualização | `recharts`, `visx`, `echarts`, `sigma` (grafos WebGL) | SVG gigante não otimizado para milhares de pontos interativos |
| Ícones vetoriais | `lucide-react` ou `@phosphor-icons/react` | Pacotes de ícones sem tree-shaking ou mistura de traços incompatíveis |
| Formulários e validação | `react-hook-form` + `zod` | Estado manual fragmentado para formulários com mais de `10` campos |
| Animações complexas e layout | `motion` (`motion/react`) | Bibliotecas sem suporte nativo a `prefers-reduced-motion` |
