# Relatório de auditoria Core Web Vitals

## 1. Resumo executivo

- **Página ou fluxo auditado:** `[rota ou URL]`
- **Fonte dos dados:** `[CrUX p75 em campo / Lighthouse laboratório (TBT como proxy de INP)]`
- **Métrica prioritária afetada:** `[LCP / INP / CLS]`
- **Sub-parte ou fase dominante:** `[ex.: LCP Element Render Delay / INP Processing Duration]`
- **Causa-raiz principal:** `[resumo objetivo do gargalo encontrado no código ou DOM]`

## 2. Panorama de métricas (alvo p75 em campo)

| Métrica | Campo (CrUX p75) | Lab (Lighthouse) | Meta oficial | Status |
| :--- | :--- | :--- | :--- | :--- |
| LCP | `[ex.: 3.8s]` | `[ex.: 3.4s]` | `<= 2.5s` | `[Bom / Precisa melhorar / Ruim]` |
| INP (proxy lab: TBT) | `[ex.: 290ms]` | `[TBT ex.: 420ms]` | `<= 200ms` | `[Bom / Precisa melhorar / Ruim]` |
| CLS | `[ex.: 0.18]` | `[ex.: 0.15]` | `<= 0.1` | `[Bom / Precisa melhorar / Ruim]` |

## 3. Decomposição técnica

- **LCP (4 sub-partes):** TTFB `[ms]` | Resource Load Delay `[ms]` | Resource Load Duration `[ms]` | Element Render Delay `[ms]`.
- **INP (3 fases):** Input Delay `[ms]` | Processing Duration `[ms]` | Presentation Delay `[ms]`.

## 4. Achados ordenados por impacto

1. **[Crítico]** `Recurso ou componente` -> **Causa:** `[descrição técnica]` -> **Correção exata:** `[mudança no código/HTML/CSS]` -> **Ganho esperado:** `[impacto estimado na métrica]`
2. **[Alto]** `Recurso ou componente` -> **Causa:** `[descrição técnica]` -> **Correção exata:** `[mudança no código/HTML/CSS]` -> **Ganho esperado:** `[impacto estimado na métrica]`
3. **[Médio]** `Recurso ou componente` -> **Causa:** `[descrição técnica]` -> **Correção exata:** `[mudança no código/HTML/CSS]` -> **Ganho esperado:** `[impacto estimado na métrica]`

## 5. Validação pós-mudança

- [ ] Testado em viewport mobile (`360px`) e desktop (`1440px`) com rede simulada.
- [ ] Imagem LCP sem `loading="lazy"`, com `fetchpriority="high"`, `decoding="sync"` (ou padrão) e `<link rel="preload">` / `preconnect` quando aplicável.
- [ ] Imagens abaixo da dobra com `loading="lazy"` e `decoding="async"`.
- [ ] Sem long tasks acima de `50ms` na interação crítica; `content-visibility: auto` aplicado em blocos extensos fora da dobra quando útil.
- [ ] Embeds pesados de terceiros encapsulados com padrão Facade.
- [ ] `bfcache` preservado (sem `unload`, sem `no-store` desnecessário, conexões liberadas em `pagehide`).
- [ ] Zero salto visual (CLS) e zero regressão funcional após as otimizações.
