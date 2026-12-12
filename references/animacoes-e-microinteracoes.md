# Animações e microinterações

## Princípios de motion utilitário

1. **Movimento serve à clareza espacial, nunca à decoração:** se a animação atrasa uma ação repetitiva (abrir comando rápido, trocar de aba, marcar item), ela deve ser instantânea ou ter no máximo `150 ms`.
2. **Ações frequentes são rápidas; mudanças de contexto são graduais:** calibre a duração pelo peso da mudança na tela.
3. **Interrompível sempre:** prefira transições CSS ou molas interrompíveis em vez de keyframes que travam ou piscam quando o usuário clica rápido duas vezes.
4. **GPU-only e acessível:** anime apenas `transform` e `opacity`; respeite `@media (prefers-reduced-motion: reduce)` em 100% dos componentes.
5. **Proíba `scale(0)` em UI:** elementos não devem surgir do nada; anime a partir de `scale(0.95)` a `scale(0.97)` combinados com `opacity: 0`.

## Curvas de easing recomendadas

- **Entrada e saída de UI (`ease-out` forte):** `cubic-bezier(0.22, 1, 0.36, 1)`. Resposta imediata ao clique com desaceleração suave no destino.
- **Mudança de posição em tela (`ease-in-out`):** `cubic-bezier(0.4, 0, 0.2, 1)`. Ideal para elementos que já estão visíveis e trocam de lugar.
- **Evite `ease-in` em entradas:** produz sensação de atraso e interface pesada.

## Tabela de durações

| Interação | Duração ideal | Observação prática |
| :--- | :--- | :--- |
| Hover e estado de botão | `100` a `140 ms` | Nunca use `transition-all`; proteja hover com `@media (hover: hover) and (pointer: fine)` |
| Popover, dropdown e tooltip | `140` a `180 ms` | Escala sutil `0.95` ou `0.97 -> 1` com `opacity: 0 -> 1` |
| Modal, drawer e sheet | `200` a `260 ms` | Faça a saída cerca de `20%` mais rápida que a entrada |
| Acordeão expansível | `180` a `240 ms` | Anime `grid-template-rows: 0fr` para `1fr` (evite animar `height` ou `max-height`) |
| Stagger em listas | `20` a `35 ms` por item | Limite o total acumulado a `250 ms` para não travar leitura |

## Física de molas e Motion (React)

- **Interativa com resposta firme:** `stiffness: 420`, `damping: 32`, `mass: 0.8`. Evite bounce exagerado em aplicativos produtivos.
- **Retorno de gesto (drag e bottom sheet):** preserve a velocidade inicial (`velocity`) do ponteiro ao soltar para manter continuidade física.
- **Montagem inicial limpa:** use `initial={false}` em `<AnimatePresence>` para evitar animações de entrada indesejadas na primeira renderização da tela.
- **Acessibilidade global em React:** envolva a raiz da aplicação com `<MotionConfig reducedMotion="user">` para respeitar automaticamente a preferência do sistema.

## Microinterações, origem espacial e polimento

1. **Hover protegido para dispositivos de precisão:** envolva estados `:hover` com `@media (hover: hover) and (pointer: fine)` para evitar hover preso após toque em celulares e tablets.
2. **Botões táteis:** aplique leve compressão no `:active` (`scale(0.98)`) em botões primários ou táteis, sem deslocamento que faça o texto vibrar ou borre a renderização.
3. **Tooltips inteligentes:** o primeiro tooltip de um grupo abre com pequeno atraso (`300` a `450 ms`) para não poluir passagens acidentais do cursor; tooltips seguintes em sequência abrem em `0 ms`.
4. **Popovers com origem real (`transform-origin`):** alinhe a origem ao canto do gatilho (`origin-top-right`, `origin-bottom-left`) com deslocamento curto (`4px` a `6px`), nunca escalando do centro arbitrário da tela.
5. **Alvos de clique vs. áreas de toque:** no desktop, controles compactos podem ter `24px` a `32px` visuais; em mobile, garanta área de toque mínima de `44x44px` (iOS) ou `48x48px` (Android) expandindo a hitbox via pseudo-elemento `::after` sem deformar o visual.
6. **Prevenção de flicker e reflow:** ao trocar texto dentro de um botão ou badge (ex.: "Copiar" -> "Copiado"), fixe `min-width` ou faça crossfade em camadas absolutas para não empurrar elementos vizinhos.
7. **Sem abuso de camadas GPU:** evite `will-change: transform` em itens de listas longas (consome memória de textura e degrada FPS) e evite `backdrop-blur` caro em contêineres com rolagem contínua.
8. **Nitidez de texto e elevação natural:** anime o wrapper e nunca aplique `scale` diretamente no nó de texto para evitar salto de anti-aliasing na fonte; combine sombras em pelo menos 2 camadas (ambiente + direta) com bordas levemente tintadas no matiz do fundo.

## Regra de `prefers-reduced-motion`

```css
@media (prefers-reduced-motion: reduce) {
  *:not([data-reduced-motion="fade"]), *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Quando o componente precisar de feedback visual mesmo em modo reduzido, marque-o com `data-reduced-motion="fade"` e troque deslocamentos espaciais por fade curto de opacidade (`100 ms`) ou mudança direta de estado.
