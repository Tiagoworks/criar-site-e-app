# Landing pages e conversão

## Vibe discovery antes de codar

Responda 4 perguntas concretas antes de desenhar seções ou escrever copy:

1. **Quem visita e com qual urgência?** Um CTO avaliando risco técnico exige prova arquitetural; um criador buscando velocidade quer ver o resultado em segundos.
2. **Qual é o momento aha visual do produto?** Defina o que comprova o valor imediatamente: prévia interativa, comparativo real de antes e depois ou fluxo claro em 3 etapas.
3. **Qual objeção trava o clique?** Mapeie a principal barreira (preço, curva de aprendizado, privacidade, migração ou lock-in) para respondê-la na página.
4. **Qual é a única conversão desejada?** Escolha uma ação principal (criar conta, testar demo, agendar conversa ou baixar) e alinhe todos os CTAs a ela.

## Arquitetura above the fold e mídia no hero

- Use `min-height: 100svh` como base estável em mobile (ou `100dvh` quando quiser acompanhar a retração da barra do navegador sem estourar o viewport) para fechar o hero com clareza e sem esmagar o CTA.
- Entregue 3 elementos imediatos: headline específica (benefício concreto, nunca slogan abstrato), prova visual real do produto e 1 CTA primário inconfundível.
- Nunca bloqueie o hero com vídeo pesado ou animação longa de entrada; o conteúdo principal precisa pintar rápido para manter LCP abaixo de `2.5s`.
- **Vídeo no hero:** sempre declare `poster` otimizado (garante pintura rápida do LCP), `autoplay muted playsinline loop` (`autoPlay muted playsInline loop` em React/JSX, para reprodução automática confiável em iOS e desktop) e substitua o vídeo por imagem estática quando `@media (prefers-reduced-motion: reduce)` estiver ativo.

## Progressão narrativa de objeção para prova

Evite empilhar blocos repetitivos de "3 ícones com texto genérico". Estruture a página em sequência lógica:

1. **Promessa e contexto (Hero):** o que muda para o usuário e como o produto se parece.
2. **Dor e mecanismo:** por que o jeito atual falha e qual mecanismo concreto resolve o problema.
3. **Prova tangível:** fluxo em uso real, prévia interativa, números verificáveis ou comparativo objetivo.
4. **Quebra de objeções e FAQ:** responda dúvidas reais sobre preço, segurança, integração e tempo de adoção.
5. **CTA final limpo:** retome a promessa principal com atrito mínimo.

## Fronteira de copy e oferta

Para redação persuasiva, psicologia de conversão, precificação e tratamento de objeções, delegue para `copy-de-vendas-e-conversao`; para humanização editorial e microcopy natural em PT-BR sem foco comercial, delegue para `escrita-humana-sem-ia-ptbr`. Mantenha aqui apenas a hierarquia de slots visuais (1 CTA primário por dobra, sem carrosséis lentos nem prova social fictícia).

## Coreografia de scroll e performance

1. **Apenas propriedades compositor-friendly:** anime somente `transform` e `opacity`. Evite animar `top`, `height`, `width` ou `box-shadow` durante o scroll.
2. **Animações ligadas ao scroll:** use `scroll-timeline` (ou `animation-timeline: view()`) em CSS quando suportado, ou `useScroll` + `useTransform` em React/Motion. Nunca chame `setState` dentro de listener de scroll.
3. **Proteção de `position: sticky`:** use `overflow-x: clip` (nunca `overflow: hidden` ou `overflow-x: hidden`) nos ancestrais de elementos sticky para evitar que o posicionamento fixo pare de funcionar.
4. **Threshold seguro de visibilidade:** dispare reveals com `IntersectionObserver` (`rootMargin: '0px 0px -10% 0px'`, disparando uma única vez) para que nenhuma seção fique presa invisível em telas curtas.
5. **Hero imediato:** mantenha elementos acima da dobra visíveis na primeira pintura, sem depender de hidratação pesada para aparecer.
6. **Acessibilidade obrigatória:** sob `@media (prefers-reduced-motion: reduce)`, remova deslocamentos espaciais e mantenha apenas fade curto ou estado estático.
7. **Ritmo visual variado:** alterne densidade entre seções (hero amplo -> faixa de prova compacta -> bloco visual assimétrico -> tabela ou FAQ objetivo) para sustentar leitura sem fadiga.

## SEO técnico verificável

Antes de publicar a página, valide os metadados estruturais mínimos:

- **Metadados únicos:** defina `<title>` (50 a 60 caracteres) e `<meta name="description">` (120 a 160 caracteres) exclusivos por rota, alinhados à promessa da página.
- **URL canônica:** declare `<link rel="canonical" href="https://...">` absoluto para evitar duplicação por parâmetros de campanha (`utm_*`).
- **Open Graph completo:** inclua `og:title`, `og:description`, `og:type`, `og:url` e `og:image` com URL absoluta (`https://...`) e dimensões explícitas (`og:image:width` e `og:image:height`, ex.: `1200x630`).
- **Rastreamento e indexação:** mantenha `robots.txt` apontando para um `sitemap.xml` válido e confirme que páginas públicas não carregam `noindex` acidental.
- **Dados estruturados reais:** adicione `JSON-LD` (`SoftwareApplication`, `Product`, `Organization` ou `FAQPage`) somente para entidades e informações visíveis de fato na página, sem avaliações ou preços fictícios.
