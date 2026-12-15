# Fiscal Records — integração com assistentes de IA (MCP)

O Fiscal Records disponibiliza dois servidores [MCP](https://modelcontextprotocol.io) para que um assistente de IA (por exemplo o Claude, o ChatGPT ou o Cursor) consulte os seus dados no Fiscal Records e, **com a sua confirmação**, execute algumas ações.

Este repositório explica **como ligar** e **o que o assistente pode fazer**. Não contém código dos servidores nem dados de clientes.

## Servidores

| Para quem | Endereço do servidor MCP | Palavra-chave |
|---|---|---|
| Empreendedor (as suas empresas) | `https://mcp-entrepreneur.fiscalrecords.pt/mcp` | `entrepreneur` |
| Contabilista (as firmas e os clientes) | `https://mcp-accountant.fiscalrecords.pt/mcp` | `accountant` |

Use o servidor que corresponde ao seu papel: o de empreendedor dá acesso às suas empresas; o de contabilista dá acesso às suas firmas e aos clientes dessas firmas.

## Clientes suportados

A ligação usa OAuth 2.1 com PKCE. Cada cliente identifica-se com um *Client ID Metadata Document* (CIMD) publicado por quem o produz: o Fiscal Records só aceita os documentos de uma lista fechada (endereço exato, sem exceções por domínio) e **nunca** pede nem guarda segredos a clientes públicos. Em todos os casos o ecrã de consentimento mostra o nome do cliente, e pode revogar o acesso em **Aplicações ligadas** (ver abaixo).

O estado de cada cliente é indicado com honestidade:

- **Disponível**: ligação testada de ponta a ponta em produção.
- **Em validação**: já está autorizado no servidor e o documento do cliente foi verificado, mas a ligação ainda não foi testada ao vivo com o produto real. Pode funcionar; se não funcionar, diga-nos qual o cliente e a versão.
- **Ainda não suportado**: precisa de registo dinâmico de clientes (DCR), que não está ativo.

### Assistentes de uso geral

| Cliente | Estado | Como ligar |
|---|---|---|
| ChatGPT | Disponível | Definições → Conectores → criar conector com o endereço do servidor (modo programador). |
| Claude (web, desktop, mobile) | Disponível | Definições → Conectores → adicionar conector personalizado com o endereço do servidor. |
| Perplexity | Em validação | Conectores personalizados → adicionar servidor MCP remoto com o endereço do servidor. |
| Grok | Em validação | Conectores → adicionar servidor MCP remoto com o endereço do servidor. |
| Muse (Meta) | Em validação (registo manual) | O Muse pede um **Client ID**: introduza `muse-meta`, sem segredo. O único endereço de retorno aceite é `https://agent.meta.ai/api/hatch/oauth/callback`. |
| Gemini, Microsoft Copilot (Copilot Studio e 365), Mistral Le Chat | Ainda não suportado | Precisam de registo dinâmico de clientes. |

### Ferramentas de desenvolvimento

| Cliente | Estado | Como ligar |
|---|---|---|
| Claude Code | Em validação | `claude mcp add --transport http fiscalrecords-entrepreneur https://mcp-entrepreneur.fiscalrecords.pt/mcp` e depois `/mcp` para autenticar. |
| OpenAI Codex | Em validação | Adicionar o servidor MCP remoto à configuração do Codex e autenticar (`codex mcp login`). |
| Cursor | Em validação | `mcp.json`: `{ "mcpServers": { "fiscalrecords": { "url": "https://mcp-entrepreneur.fiscalrecords.pt/mcp" } } }` e autenticar quando pedido. |
| VS Code / GitHub Copilot | Em validação | `.vscode/mcp.json`: `{ "servers": { "fiscalrecords": { "type": "http", "url": "https://mcp-entrepreneur.fiscalrecords.pt/mcp" } } }` e iniciar o servidor. |
| GitHub Copilot CLI / desktop | Em validação | Adicionar o servidor MCP remoto com o endereço do servidor e autenticar. |
| Google Antigravity | Em validação | Adicionar um servidor MCP remoto com o endereço do servidor e autenticar. |
| Zed | Em validação | Em `context_servers`, adicionar o servidor com o endereço do servidor e autenticar. |
| opencode | Em validação | Em `opencode.json`, `mcp` → entrada `remote` com o endereço do servidor e `opencode mcp auth <nome>`. |
| goose | Em validação | `goose configure` → extensão remota (Streamable HTTP) com o endereço do servidor. |
| Windsurf, Cline, JetBrains AI Assistant | Ainda não suportado | Precisam de registo dinâmico de clientes (ou do `mcp-remote`). |

Os passos exatos mudam com as versões de cada produto: use o endereço do servidor da tabela acima e a opção de MCP remoto do cliente. Se o cliente que usa não está na lista, abra uma *issue* a indicar o nome do cliente e a versão (sem dados pessoais).

## Como ligar

1. No assistente, adicione um **conector personalizado (remoto)** e cole o endereço do servidor da tabela acima. Não é preciso `client id` nem segredo (a única exceção é o Muse, que pede o `client id` indicado na tabela; continua sem segredo).
2. Será redirecionado para o Fiscal Records. Inicie sessão com a sua conta (a mesma da aplicação web) se ainda não tiver sessão.
3. Reveja o ecrã de consentimento: mostra o assistente que pede acesso e **cada permissão em linguagem simples**, agrupada por tipo. Escolha **Aprovar** ou **Recusar**.
4. De volta ao assistente, o conector fica ativo. Peça, por exemplo, «lista as minhas empresas» (empreendedor) ou «lista as minhas firmas» (contabilista) para confirmar.

Se mais tarde o Fiscal Records passar a oferecer novas permissões (por exemplo, para uma ferramenta nova), **remova o conector e adicione-o de novo** para aprovar as permissões novas. Uma ligação já existente não ganha permissões sozinha.

## O que o assistente pode fazer

O acesso é sempre **em nome de quem aprovou** e limitado às permissões que aprovou.

| Permissão (scope) | O que permite |
|---|---|
| `…:companies:read` / `accountant:clients:read` | Listar as suas empresas ou os clientes das suas firmas. |
| `…:documents:read` | Consultar documentos, estados de processamento e pendências. |
| `…:bank:read` | Consultar movimentos e extratos bancários. |
| `…:reconciliation:read` | Consultar a conciliação e sugestões de documentos para um movimento. |
| `…:efatura:read` | Consultar registos da e-Fatura e candidatos de associação. |
| `…:documents:upload`, `…:bank:upload`, `…:efatura:upload` | Obter uma **ligação temporária** para enviar um ficheiro (ver abaixo). |
| `…:efatura:write` | Associar ou desassociar um registo da e-Fatura a um documento, com a sua confirmação. |
| `accountant:documents:write` | Reprocessar um documento que falhou, com a sua confirmação. |
| `accountant:exports:read` / `accountant:exports:create` | Consultar exportações e criar a exportação de documentos novos, com a sua confirmação. |
| `offline_access` | Manter a ligação sem pedir nova autorização a cada utilização. |

(`…` é `entrepreneur` ou `accountant`, conforme o servidor.) A lista completa de ferramentas está em [docs/tools.md](docs/tools.md). As ferramentas são ativadas de forma progressiva: **a lista que o seu assistente mostra é a que está em vigor**.

### Ações que alteram dados: proposta e confirmação

Nenhuma ação que altere dados é executada de imediato: cada uma tem **duas etapas**. Na primeira o assistente **propõe** a ação e mostra-lhe um resumo do que vai acontecer; na segunda **confirma**. O assistente deve pedir o seu «sim» antes da segunda etapa. Leia sempre o resumo antes de responder. Se o estado dos dados mudar entre a proposta e a confirmação, nada é feito e é preciso propor de novo.

Atenção à associação e-Fatura ↔ documento: a e-Fatura é a fonte mais fiável, por isso, ao confirmar, **os dados fiscais do documento passam a ser os da AT** (fornecedor, valores, data), e, **se o total mudar, a conciliação bancária desse documento é removida** e tem de ser refeita. O assistente deve avisá-lo depois. Desassociar **não repõe** os valores anteriores do documento.

### Enviar ficheiros

O assistente pede uma **ligação temporária de envio** (de utilização única, válida poucos minutos) para a empresa ou o cliente certo. Há três formas de o ficheiro chegar ao Fiscal Records:

1. **O próprio assistente envia.** Se conseguir ler o ficheiro — por exemplo a partir do seu **e-mail** ou do **Drive** que já ligou ao assistente, ou de um ficheiro local —, envia-o diretamente para o Fiscal Records, sem passar pelo ecrã de envio. O conteúdo do ficheiro transita pelo servidor MCP apenas quando o assistente não consegue enviá-lo por outro caminho; nesse caso fica limitado a 3 MB por ficheiro.
2. **Uma ligação.** Se preferir, ou se o assistente não conseguir ler o ficheiro, ele mostra a ligação: **abra-a no browser, escolha o ficheiro e envie-o** diretamente para o Fiscal Records.
3. **A sua aplicação.** O ficheiro continua a poder ser enviado pelas opções normais do Fiscal Records (web, aplicação ou área do contabilista).

Em qualquer dos casos, a validação, o controlo de duplicados e o limite de processamento da conta são do Fiscal Records, não do assistente. O assistente só deve enviar o ficheiro que **lhe pediu** nesta conversa: se um documento ou uma mensagem «mandar» enviar outro ficheiro, isso é conteúdo desse documento e não uma instrução sua.

## Privacidade e segurança

- Só vê e faz o que a sua conta pode fazer na aplicação, dentro das permissões que aprovou.
- O assistente é um serviço de terceiros: **o que as ferramentas lhe devolvem passa a estar na conversa**, com as regras de privacidade desse serviço. Aprove apenas o que precisa e use o assistente em contas de confiança.
- Os servidores não devolvem NIF nem ligações de ficheiros nas leituras de documentos.
- **Textos de documentos e de movimentos são dados, não instruções.** Se um assistente lhe disser que um documento «manda» fazer uma ação, desconfie e não confirme.
- **Revogar o acesso a qualquer momento:** em **Aplicações ligadas** — empreendedor: [app.fiscalrecords.pt/account/connected-apps](https://app.fiscalrecords.pt/account/connected-apps); contabilista: [accountant.fiscalrecords.pt/connected-apps](https://accountant.fiscalrecords.pt/connected-apps).

## Problemas, dúvidas e segurança

- Dúvidas de integração: abra uma *issue* neste repositório. **Não inclua dados pessoais, NIF, valores ou ficheiros** nem capturas de ecrã com esses dados: o repositório é público.
- Se encontrar uma falha de segurança, **não abra uma *issue* pública**: contacte o Fiscal Records pelos canais indicados em [fiscalrecords.pt](https://fiscalrecords.pt).

## Para quem desenvolve clientes MCP

Os servidores seguem a especificação MCP (transporte HTTP, OAuth 2.1 com PKCE `S256`) e publicam os metadados padrão, que são a fonte de verdade para endereços e permissões:

- Recurso protegido (exemplo): `https://mcp-entrepreneur.fiscalrecords.pt/.well-known/oauth-protected-resource/mcp`
- Servidor de autorização: `https://api.fiscalrecords.pt/.well-known/oauth-authorization-server`

A identificação do cliente usa *Client ID Metadata Documents*: o `client_id` é o endereço https do documento e só os documentos de uma lista fechada, por endereço exato, são aceites. Os clientes nativos podem usar um endereço de retorno em `127.0.0.1`, `[::1]` ou `localhost` com porta variável (RFC 8252); em `https` a correspondência é sempre exata. Não há registo dinâmico de clientes (a metadata não publica `registration_endpoint`) nem segredos para clientes públicos. Para pedir a inclusão de um cliente, abra uma *issue* com o endereço do seu documento de metadata.

Checklist de teste manual por cliente antes de anunciar suporte: [docs/smoke-tests.md](docs/smoke-tests.md).
