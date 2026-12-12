# Auditoria e polimento de UI

<!-- Derivado de pbakaus/impeccable (Apache-2.0); modificado por Tiagoworks. -->

Escolha o modo operacional certo da skill conforme o gargalo da tela (estes são modos operacionais da skill, não comandos slash de interface). Em revisões completas, siga a ordem `Modo audit` -> `Modo distill` -> `Modo polish` e combine `Modo quieter`, `Modo harden`, `Modo clarify` ou `Modo bolder` conforme o sintoma encontrado.

## Modos de intervenção

### 1. Modo audit para diagnóstico estrutural

Use antes de editar código para mapear falhas concretas em vez de mexer por gosto pessoal:

- Inventarie inconsistências de espaçamento, tipografia fora de escala, alinhamento quebrado e elementos órfãos.
- Verifique contraste WCAG AA: mínimo `4.5:1` para texto normal e `3:1` para texto grande (`>= 24px` normal ou `>= 18.66px` bold), ícones funcionais e bordas de inputs.
- Cheque semântica e acessibilidade: `<button>` para ações no app vs `<a>` com `href` para navegação, link `Skip to content` no topo, `aria-label` obrigatório em botões só com ícone, hierarquia sequencial de headings (`h1` -> `h2` -> `h3` sem pular níveis), `aria-live` (`polite` ou `assertive`) em feedback dinâmico e retorno de foco ao gatilho ao fechar modais e popovers.
- Confirme ergonomia de ações e estados: ações destrutivas separadas e nunca com foco padrão; ação primária à direita inferior de diálogos e formulários com cancelar à esquerda; skeletons espelhando a geometria final (zero CLS); nenhuma tela sem saída (todo estado vazio ou erro oferece próxima ação).
- Verifique estados faltantes: hover, focus-visible, disabled, erro, vazio e carregamento.
- Teste quebra de layout em `360px`, `768px` e `1440px`, buscando overflow horizontal e textos cortados sem tratamento.

Classifique todos os achados por impacto:

1. **Crítico:** bloqueia uso, quebra fluxo, falha de contraste severa ou impede navegação por teclado.
2. **Alto:** confunde hierarquia visual, esconde ação primária ou gera ruído operacional constante.
3. **Polimento:** desalinhamentos sutis, raios inconsistentes, microcopy frouxa ou transições brutas.

### 2. Modo distill para redução de carga cognitiva

Use quando a tela estiver poluída, cansativa ou com competição excessiva por atenção:

- Remova contadores duplicados, ícones puramente decorativos e rótulos que repetem o óbvio.
- Colapse configurações secundárias em acordeões ou abas fechadas por padrão.
- Deixe apenas 1 ação primária destacada no topo ou no ponto focal do bloco; rebaixe o restante para estilo secundário ou fantasma.
- Elimine caixas aninhadas desnecessárias quando espaço em branco e alinhamento já resolvem a separação.

### 3. Modo polish para acabamento de produção

Use quando a estrutura já está certa, mas a interface ainda parece inacabada:

- Alinhe baseline de ícones, textos e controles na mesma linha (`items-center`, altura de linha coerente).
- Normalize raios de borda em todo o módulo e aplique a fórmula de raios concêntricos em elementos aninhados: `radius_interno = max(0, radius_externo - padding)`.
- Garanta consistência de `:hover`, `:active`, `:focus-visible` e `:disabled` em todos os controles interativos.
- Substitua `transition-all` por propriedades explícitas (`transition-colors`, `transition-transform`, `transition-opacity`).
- Aplique `font-variant-numeric: tabular-nums` em números, preços, tabelas e contadores para evitar tremor horizontal.
- Defina `scroll-margin-top` em títulos com âncora (`#secao`) para que cabeçalhos fixos não cubram o alvo ao navegar.
- Declare `color-scheme: dark` no `<html>` em temas escuros junto com `<meta name="theme-color">` no tom do fundo para alinhar scrollbars e controles nativos.
- Marque nomes de marca, tokens de código e identificadores técnicos com `translate="no"` para impedir que a tradução automática do navegador corrompa o texto.

### 4. Modo bolder para elevação de identidade

Use quando a interface funciona, mas parece um template genérico sem personalidade:

- Troque fundos planos por camadas tonais reais (`canvas` -> `surface` -> `elevated`) com bordas sutis de separação.
- Aumente o contraste tipográfico entre título principal, subtítulos e corpo (tamanho, peso e tracking).
- Introduza uma assinatura visual contida e repetível (detalhe de grid, acento de borda, tipografia display ou ritmo assimétrico controlado) sem excesso decorativo.

### 5. Modo quieter para acalmar ruído visual

Use quando a interface grita demais (cores saturadas em excesso, bordas pesadas, sombras agressivas ou badges disputando atenção):

- Reduza saturação de superfícies secundárias e substitua bordas sólidas duras por transparência calibrada (`--border-subtle`).
- Remova animações contínuas desnecessárias (pulsos, brilhos e gradientes animados) que competem com o conteúdo principal.
- Rebaixe metadados e rótulos auxiliares para `--text-secondary` ou `--text-muted` para devolver respiro à leitura.

### 6. Modo harden para blindagem de casos extremos

Use antes de liberar telas críticas para produção:

- Teste textos extremamente longos (nomes, e-mails, títulos sem espaço) com `min-w-0`, `truncate` ou `break-words`.
- Valide dados ausentes, listas com 0 itens, listas com 1.000 itens, falhas de rede com ação de tentar novamente e duplo clique em botões de envio (estado `pending` / `disabled`).
- Confirme que modais travam o foco interno (focus trap), fecham com `Escape` e devolvem o foco ao elemento que os abriu.

**Formulários acessíveis e validação:**

- Ligue cada campo a um `<label>` explícito via `for` e `id` (nunca use `placeholder` como substituto de rótulo).
- Marque campos inválidos com `aria-invalid="true"` e conecte a mensagem de erro ao input via `aria-describedby`.
- Declare `autocomplete` semântico (`name`, `email`, `tel`, `postal-code`, `current-password`) para acelerar preenchimento real.
- Defina `inputmode` adequado no mobile (`numeric`, `decimal`, `email`, `tel`) para abrir o teclado correto sem quebrar validação de texto.
- Valide somente após `blur` ou no envio do formulário, sem punir a digitação inicial; depois que o erro aparece, limpe assim que o valor ficar válido.
- Ao falhar o submit, leve o foco automaticamente ao primeiro campo inválido para evitar buscas manuais em telas longas.

**Higiene de segurança DOM no cliente:**

- Proíba `innerHTML`, `outerHTML` e `dangerouslySetInnerHTML` com conteúdo dinâmico sem sanitização explícita (ex.: DOMPurify).
- Valide protocolos antes de injetar URLs vindas de usuários ou APIs em `href` e `src`, bloqueando `javascript:` e `data:` maliciosos.
- Exija `rel="noopener noreferrer"` em todo link externo com `target="_blank"`.

### 7. Modo clarify para clareza de interface e microcopy

Use quando o usuário hesita antes de clicar ou não entende o estado atual do sistema:

- Troque rótulos ambíguos ("OK", "Confirmar", "Enviar") por verbos diretos ("Salvar alterações", "Excluir projeto").
- Reescreva mensagens de erro para dizer o que falhou e o próximo passo concreto de recuperação.
- Torne affordances óbvias: elementos clicáveis devem parecer clicáveis e exibir cursor e foco coerentes.

## Formato objetivo de saída para auditorias

Ao entregar uma auditoria em texto antes ou depois de corrigir o código, organize cada item em 4 campos curtos:

- **Severidade:** Crítico, Alto ou Polimento.
- **Local:** arquivo, componente ou região da tela.
- **Problema:** sintoma concreto observado (sem adjetivos vagos).
- **Correção:** alteração exata de layout, CSS, estado ou componente.
