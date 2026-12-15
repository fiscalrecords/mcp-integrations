# Checklist de teste manual por cliente

Para executar **antes de passar um cliente de «Em validação» a «Disponível»** no README. Os testes automáticos do servidor provam como o Fiscal Records trata os metadados publicados de cada cliente; não provam que o produto do cliente completa a ligação. Só este teste ao vivo o prova.

Use uma conta de teste com pelo menos uma empresa (empreendedor) ou uma firma com um cliente (contabilista). Faça o ciclo nos dois servidores quando o cliente os permitir. Não use dados reais em capturas de ecrã.

## Ciclo (repetir por cliente e por servidor)

1. **Ligar.** Adicionar o servidor (`https://mcp-entrepreneur.fiscalrecords.pt/mcp` ou `https://mcp-accountant.fiscalrecords.pt/mcp`) e iniciar a autenticação.
   - O browser abre o consentimento do Fiscal Records, sem erro de «pedido de autorização inválido».
   - O ecrã mostra o **nome do cliente correto** (não o de outro cliente) e cada permissão em linguagem simples.
2. **Aprovar** e confirmar que o cliente fica ligado (sem pedir novo login logo a seguir).
3. **Listar.** Pedir «lista as minhas empresas» (empreendedor) ou «lista as minhas firmas» (contabilista) e confirmar o resultado.
4. **Ler.** Fazer uma leitura simples: documentos recentes de uma empresa/cliente, ou movimentos bancários.
5. **Proposta + confirmação** (só se o cliente já mostra ferramentas de escrita): pedir uma ação que altera dados e confirmar que o assistente **propõe e pede o «sim»** antes de executar. Recusar e confirmar que nada mudou.
6. **Renovação.** Esperar mais de 15 minutos (ou forçar a expiração do token no cliente) e repetir a leitura sem nova autorização.
7. **Revogar.** Em **Aplicações ligadas** (empreendedor: `app.fiscalrecords.pt/account/connected-apps`; contabilista: `accountant.fiscalrecords.pt/connected-apps`) confirmar que o cliente aparece com o nome certo e revogar.
8. **Confirmar que o acesso cai.** Repetir a leitura do passo 4: tem de falhar (o cliente pede nova autorização). Reautorizar e confirmar que volta a funcionar.

## Verificações por tipo de cliente

- **Nativos (loopback):** repetir a ligação duas vezes seguidas, para provar que a **porta efémera** diferente é aceite; fechar o browser a meio e voltar a ligar.
- **Web (https):** confirmar que o regresso ao cliente acontece no endereço esperado e não noutro domínio.
- **GitHub Copilot desktop:** confirmar o regresso à aplicação pelo esquema `github-app://`.
- **Cursor e Grok:** ligar os dois com a mesma conta e confirmar que **aparecem como duas aplicações distintas**, cada uma com o seu nome.
- **ChatGPT:** confirmar que continua a renovar a ligação (`offline_access`) e que a revogação funciona.
- **Muse:** introduzir o `client id` indicado, sem segredo; confirmar que o consentimento mostra «Muse (Meta)» e que um endereço de retorno diferente é recusado (não testável a partir do Muse; coberto por testes automáticos).

## Resultado a registar (por cliente, sem dados pessoais)

Cliente e versão · servidor (empreendedor/contabilista) · passos 1–8 (ok/falha) · mensagem de erro exata, se houver · data.
