# Estrutura modular de landing page

Preencha os campos abaixo antes de codificar a página para garantir foco em conversão, clareza e velocidade.

## 0. Briefing rápido (vibe discovery)

- **Público principal e urgência:** `[quem visita e qual dor imediata traz]`
- **Momento aha visual:** `[prévia interativa, antes/depois real ou fluxo em 3 passos]`
- **Maior objeção ao clique:** `[preço, curva de aprendizado, segurança, migração]`
- **Conversão única desejada:** `[criar conta, testar demo, agendar conversa]`

## 1. Navegação enxuta

- Logo da marca.
- Até 3 links de âncora objetivos (ex.: Como funciona, Comparativo, Preços).
- 1 CTA primário alinhado à conversão principal.

## 2. Hero (`100svh` estável ou `100dvh`)

- **Headline (6 a 12 palavras):** `[verbo de resultado + quem ganha + restrição removida]`
- **Subheadline (1 a 2 linhas):** `[como o produto entrega a promessa sem jargão]`
- **CTA primário:** `[verbo de ação específico]`
- **Microcopy de redução de atrito:** `[ex.: Sem cartão · pronto em 30 segundos]`
- **Prova visual real:** `[captura real com fetchpriority="high" e decoding padrão, ou vídeo com poster + autoplay muted playsinline loop (autoPlay em React/JSX) e fallback estático para prefers-reduced-motion]`

## 3. Prova de mecanismo (como funciona)

- 3 etapas concretas mostrando o uso real do produto, sem blocos genéricos de ícones vazios.
- Cada etapa responde: entrada do usuário -> o que o produto faz -> resultado tangível.
- Se usar seções `position: sticky`, garanta `overflow-x: clip` nos ancestrais (nunca `overflow: hidden`).

## 4. Diferenciais por objeção

- Compare o jeito antigo vs. o produto com critérios verificáveis (tempo, etapas removidas, controle, custo ou confiabilidade).
- Se houver animações ligadas ao scroll, use `scroll-timeline` ou `useScroll` + `useTransform` (nunca `setState` no listener de scroll).

## 5. Confiança, preços e FAQ

- Bloco transparente de planos ou condições (quando aplicável).
- Respostas diretas para as 4 principais dúvidas que travam decisão antes do rodapé.

## 6. CTA final e rodapé limpo

- Retome a promessa principal em 1 frase curta + botão de ação idêntico ao do hero + microcopy de atrito mínimo.
- Rodapé enxuto apenas com links essenciais (contato, privacidade, termos e status).
