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

## Template base de e-mail transacional

```html
<!DOCTYPE html>
<html lang="pt-BR" xmlns="http://www.w3.org/1999/xhtml" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <meta name="x-apple-disable-message-reformatting" />
  <meta name="format-detection" content="telephone=no,address=no,email=no,date=no,url=no" />
  <meta name="color-scheme" content="light dark" />
  <meta name="supported-color-schemes" content="light dark" />
  <title>{{SUBJECT}}</title>
  <!--[if mso]>
  <noscript>
    <xml>
      <o:OfficeDocumentSettings>
        <o:AllowPNG/>
        <o:PixelsPerInch>96</o:PixelsPerInch>
      </o:OfficeDocumentSettings>
    </xml>
  </noscript>
  <![endif]-->
  <style>
    table, td {
      mso-table-lspace: 0pt;
      mso-table-rspace: 0pt;
    }
    img {
      display: block;
      border: 0;
      outline: none;
      text-decoration: none;
      -ms-interpolation-mode: bicubic;
    }
    a[x-apple-data-detectors],
    u + #body a:not(.email-cta),
    #MessageViewBody a:not(.email-cta) {
      color: inherit !important;
      text-decoration: none !important;
      font-size: inherit !important;
      font-family: inherit !important;
      font-weight: inherit !important;
      line-height: inherit !important;
    }
    @media (max-width: 600px) {
      .email-wrapper { padding: 16px 8px !important; }
      .email-pad { padding: 24px 20px !important; }
      .email-heading { font-size: 19px !important; line-height: 26px !important; }
    }
    @media (prefers-color-scheme: dark) {
      .email-bg { background-color: #11151C !important; }
      .email-card { background-color: #1A202C !important; border-color: #2D3748 !important; }
      .email-heading { color: #F7FAFC !important; }
      .email-body { color: #CBD5E0 !important; }
      .email-footer { color: #94A3B8 !important; }
    }
    [data-ogsb] .email-bg { background-color: #11151C !important; }
    [data-ogsb] .email-card { background-color: #1A202C !important; border-color: #2D3748 !important; }
    [data-ogsc] .email-heading { color: #F7FAFC !important; }
    [data-ogsc] .email-body { color: #CBD5E0 !important; }
    [data-ogsc] .email-footer { color: #94A3B8 !important; }
  </style>
</head>
<body id="body" class="email-bg" style="margin:0;padding:0;background-color:#EEF1F6;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Arial,sans-serif;color:#171B22;">
  <div style="display:none;max-height:0;overflow:hidden;opacity:0;mso-hide:all;">
    {{PREHEADER}}&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;
  </div>
  <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" class="email-bg email-wrapper" style="background-color:#EEF1F6;padding:24px 12px;mso-table-lspace:0pt;mso-table-rspace:0pt;">
    <tr>
      <td align="center">
        <!--[if mso]>
        <table role="presentation" width="600" cellpadding="0" cellspacing="0" border="0" style="mso-table-lspace:0pt;mso-table-rspace:0pt;">
          <tr>
            <td>
        <![endif]-->
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" class="email-card" style="max-width:600px;background-color:#F8FAFD;border-radius:12px;border:1px solid #DCE2EC;mso-table-lspace:0pt;mso-table-rspace:0pt;">
          <tr>
            <td class="email-pad" style="padding:32px 28px;">
              <!-- Opcional: logo @2x com width explicito -->
              <!-- <img src="{{LOGO_URL_2X}}" width="120" alt="{{BRAND_NAME}}" style="display:block;border:0;height:auto;margin:0 0 16px 0;" /> -->
              <p class="email-footer" style="margin:0 0 16px 0;font-size:13px;font-weight:600;letter-spacing:0.02em;color:#4A5568;">{{BRAND_NAME}}</p>
              <h1 class="email-heading" style="margin:0 0 12px 0;font-size:20px;line-height:28px;color:#111318;">{{HEADING}}</h1>
              <p class="email-body" style="margin:0 0 24px 0;font-size:15px;line-height:24px;color:#3B4252;">{{BODY_TEXT}}</p>
              <table role="presentation" cellpadding="0" cellspacing="0" border="0" style="mso-table-lspace:0pt;mso-table-rspace:0pt;">
                <tr>
                  <td align="center">
                    <!--[if mso]>
                    <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word" href="{{CTA_URL}}" style="height:44px;v-text-anchor:middle;width:220px;" arcsize="18%" strokecolor="#1E63F0" fillcolor="#1E63F0">
                      <w:anchorlock/>
                      <center style="color:#FFFFFF;font-family:Arial,sans-serif;font-size:14px;font-weight:bold;">{{CTA_LABEL}}</center>
                    </v:roundrect>
                    <![endif]-->
                    <!--[if !mso]><!-->
                    <a class="email-cta" href="{{CTA_URL}}" style="display:inline-block;padding:12px 22px;mso-padding-alt:0;font-size:14px;font-weight:600;line-height:20px;color:#FFFFFF;background-color:#1E63F0;text-decoration:none;border-radius:8px;border:1px solid #1E63F0;"><span style="color:#FFFFFF;">{{CTA_LABEL}}</span></a>
                    <!--<![endif]-->
                  </td>
                </tr>
              </table>
              <p class="email-footer" style="margin:24px 0 0 0;font-size:12px;line-height:18px;color:#64748B;">{{FOOTER_NOTE}}</p>
            </td>
          </tr>
        </table>
        <!--[if mso]>
            </td>
          </tr>
        </table>
        <![endif]-->
      </td>
    </tr>
  </table>
</body>
</html>
```
