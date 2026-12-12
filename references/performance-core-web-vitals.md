# Performance e Core Web Vitals

## Limiares oficiais (p75 em campo) e precedência de dados

| Métrica | Bom | Precisa melhorar | Ruim |
| :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | `<= 2.5s` | `2.5s` a `4.0s` | `> 4.0s` |
| **INP** (Interaction to Next Paint) | `<= 200ms` | `200ms` a `500ms` | `> 500ms` |
| **CLS** (Cumulative Layout Shift) | `<= 0.1` | `0.1` a `0.25` | `> 0.25` |

- **Precedência CrUX vs. Lighthouse:** trate **CrUX (p75 de campo, últimos 28 dias)** como fonte de verdade para priorização sempre que disponível; recorra ao **Lighthouse (laboratório)** para reproduzir gargalos localmente e use **TBT (Total Blocking Time)** como proxy de **INP** em cargas sintéticas.

## Diagnóstico e correção por métrica

### LCP e suas 4 sub-partes

Decomponha o LCP antes de otimizar para atacar o gargalo certo:

1. **TTFB (Time to First Byte):** reduza latência de servidor, cache de borda/CDN e redirecionamentos encadeados.
2. **Resource Load Delay:** garanta que a imagem ou fonte LCP seja descoberta imediatamente no HTML inicial; use `<link rel="preload">` para o recurso crítico e `<link rel="preconnect">` para origens externas essenciais (CDN de mídia ou fontes).
3. **Resource Load Duration:** comprima mídia em `AVIF` ou `WebP`, use `srcset` e `sizes` reais e elimine cadeias de requisição em cascata (HTML -> JS -> fetch -> imagem).
4. **Element Render Delay:** remova CSS/JS bloqueante no `<head>`, evite renderizar o hero apenas após hidratação pesada e use `font-display: swap` ou `optional` com subconjuntos (`unicode-range`).

Regras de atributo de imagem:
- **Imagem LCP (acima da dobra):** nunca aplique `loading="lazy"`; use `fetchpriority="high"` e mantenha `decoding="sync"` (ou padrão) para não atrasar a pintura do elemento principal.
- **Imagens abaixo da dobra:** aplique `loading="lazy"` e `decoding="async"`.

### INP e suas 3 fases

Analise onde o clique ou digitação perde tempo:

1. **Input Delay:** a thread principal já estava ocupada antes do evento disparar. Reduza scripts pesados na carga inicial e evite long tasks (> `50ms`).
2. **Processing Duration:** o handler do evento executa trabalho síncrono caro. Quebre trabalho com `startTransition`, Web Workers, `scheduler.yield` ou chunking assíncrono, aplique debounce em buscas e evite layout thrashing (`offsetHeight` ou `getBoundingClientRect` logo após escrita no DOM).
3. **Presentation Delay:** o navegador demora para recalcular estilo, layout e pintura após o estado mudar. Virtualize listas longas (`@tanstack/react-virtual`) e aplique `content-visibility: auto` com `contain-intrinsic-size` em seções extensas fora da dobra.

### CLS (estabilidade visual)

- Reserve explicitamente `width` e `height` (ou `aspect-ratio`) em todas as imagens, vídeos, iframes, anúncios e embeds.
- Use skeletons espelho com a mesma altura estrutural do conteúdo final.
- Nunca injete banners, barras de aviso ou notificações no topo empurrando o conteúdo para baixo após a primeira pintura; use overlay fixo ou espaço reservado desde o início.
- Combine fontes de fallback com métricas compatíveis (`size-adjust` quando aplicável) para reduzir salto tipográfico na troca da webfont.

## Ordem de impacto em React e Next.js

Atue nesta sequência de prioridade para obter o maior ganho real com menos código:

1. **Prioridade 1 (Crítico): eliminar cascatas assíncronas.** Dispare buscas independentes em paralelo com `Promise.all`, empurre `await` para o ramo onde o dado é realmente usado e paralelize fetches no servidor com `<Suspense>` em vez de bloquear toda a árvore.
2. **Prioridade 2 (Crítico): cortar peso de bundle inicial.** Evite barrel imports que puxam bibliotecas inteiras no build, carregue gráficos, editores e modais pesados sob demanda com `next/dynamic` ou `React.lazy`, e mantenha lógica pesada fora da fronteira `"use client"`.
3. **Prioridade 3 (Médio): eliminar re-renders desnecessários.** Use inicialização preguiçosa `useState(() => ...)` para cálculos iniciais, combine múltiplos `.filter` e `.map` em uma passagem única, derive estado durante o render em vez de sincronizar com `useEffect` e adote `setState(prev => ...)` para manter callbacks estáveis.

## Embeds de terceiros (padrão Facade) e `bfcache`

- **Padrão Facade:** substitua embeds pesados (YouTube, mapas interativos, widgets de chat) por uma fachada estática leve (imagem + botão de iniciar) e carregue o iframe ou script real somente após clique ou interação do usuário.
- **Preservação do `bfcache` (Back/Forward Cache):**
  - Nunca registre listeners de `unload` (prefira `pagehide` e `visibilitychange`).
  - Evite `Cache-Control: no-store` em páginas navegáveis que não carregam dados altamente sensíveis.
  - Feche ou pause conexões abertas (WebSockets, IndexedDB locks) no evento `pagehide` para liberar o cache instantâneo ao voltar/avançar no histórico.

## Fluxo prático de otimização

1. Inspecione CrUX (quando disponível) e Lighthouse, identificando o elemento LCP, TBT/long tasks e deslocamentos de layout.
2. Priorize correções de maior impacto real (sub-parte dominante do LCP, fase dominante do INP, reserva de espaço e facades de terceiros).
3. Valide em viewport mobile e desktop com rede simulada e confirme zero regressão visual.
