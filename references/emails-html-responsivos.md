# E-mails HTML responsivos

Para disparo no servidor (Resend, Postmark, SES), filas, SPF/DKIM/DMARC e webhooks de bounce/supressão, delegue para `construir-backend-e-apis`.

## Regras estruturais para clientes de e-mail

1. **Declaração HTML e namespaces MSO:** inclua `xmlns="http://www.w3.org/1999/xhtml"`, `xmlns:v="urn:schemas-microsoft-com:vml"` e `xmlns:o="urn:schemas-microsoft-com:office:office"` na tag `<html>`, além do bloco MSO de 96 DPI (`o:OfficeDocumentSettings` com `o:AllowPNG` e `o:PixelsPerInch`) para evitar imagens borradas ou ampliadas no Outlook Windows.
2. **Layout híbrido com ghost tables:** não dependa de `display: grid` ou `display: flex` para a estrutura principal. Use `<table role="presentation">` com `mso-table-lspace:0pt; mso-table-rspace:0pt;` e ghost tables (`<!--[if mso]>...<![endif]-->`) para travar o container de `600px` e colunas no Outlook Desktop.
3. **Largura segura e responsividade mobile:** mantenha o container principal em `max-width:600px` com `width="100%"`, inclua `<meta name="x-apple-disable-message-reformatting" />` no `<head>` e adicione `@media (max-width: 600px)` no `<style>` para ajustar padding, largura de colunas e tamanho de fonte em celulares.
4. **CSS inline obrigatório:** estilos críticos (cor de texto, fonte, tamanho, `line-height`, padding, fundo e bordas) devem ficar inline. O bloco `<style>` no `<head>` atua como aprimoramento progressivo para media queries, dark mode e correção de links automáticos.
5. **Botões CTA à prova de bala:** use tabela + link `display:inline-block` com `mso-padding-alt` e fallback VML `<v:roundrect>` dentro de `<!--[if mso]>` para preservar cantos arredondados, largura e área clicável no Outlook Desktop.
6. **Imagens sem espaços extras e prontas para retina:** aplique `display:block; border:0; outline:none; text-decoration:none;`, declare o atributo HTML `width` explícito (em pixels inteiros) e exporte assets em `@2x` (ex.: imagem de `240px` renderizada em `width="120"`).
7. **Acessibilidade e entregabilidade:** inclua `preheader` oculto logo após `<body>`, atributo `alt` descritivo em toda imagem e versão texto puro coerente no disparo.

## Matriz de compatibilidade por cliente

| Cliente | Limitações e riscos críticos | Ação recomendada |
| :--- | :--- | :--- |
| **Outlook Desktop (Windows / MSO)** | Ignora `max-width` em `<div>`, `border-radius`, `flexbox`, `grid` e paddings em `<a>`; distorce imagens em telas HiDPI. | Use ghost tables `<!--[if mso]>`, bloco 96 DPI, `mso-table-lspace/rspace:0pt`, `mso-padding-alt` e `<v:roundrect>` nos botões. |
| **Outlook Web e Mobile (Dark Mode)** | Injeta atributos `[data-ogsc]` (cor de texto) e `[data-ogsb]` (fundo) para recolorir elementos automaticamente. | Declare seletores `[data-ogsc]` e `[data-ogsb]` no `<style>` para preservar contraste de marca e botões. |
| **Gmail (Web e App)** | Remove `<style>` inválido ou longo e aplica clipping acima de `102 KB`; transforma datas e endereços em links azuis. | Mantenha o HTML abaixo de `80 KB`, estilos críticos inline e corrija links automáticos com `u + #body a:not(.email-cta)` (e `#MessageViewBody a:not(.email-cta)`), marcando o CTA com `.email-cta` e protegendo o rótulo em `<span style="color:#FFFFFF;">`. |
| **Apple Mail e iOS** | Reescalona o layout sem meta tag própria, cria links azuis em telefones/datas (`x-apple-data-detectors`) e aplica dark mode nativo. | Adicione `x-apple-disable-message-reformatting`, zere `a[x-apple-data-detectors]` e declare `color-scheme` + `@media (prefers-color-scheme: dark)`. |

## Defesa de dark mode e links automáticos

- Declare `<meta name="color-scheme" content="light dark">` e `<meta name="supported-color-schemes" content="light dark">` no `<head>`.
- Combine `@media (prefers-color-scheme: dark)` (Apple Mail / iOS) com `[data-ogsc]` e `[data-ogsb]` (Outlook) para manter legibilidade consistente.
- Evite PNGs escuros com fundo transparente sem contorno ou placa de apoio, pois desaparecem quando o cliente inverte o fundo.
- Prefira fundos suavizados (`#EEF1F6` e `#F8FAFD`) em vez de branco puro estourado quando o design permitir, e declare pilha de fontes do sistema (`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif`).
- Neutralize links azuis automáticos em Apple Mail (`a[x-apple-data-detectors]`) e Gmail (`u + #body a`) para que datas, números e endereços sigam a cor do texto.
