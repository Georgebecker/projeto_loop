# workspace — campo de ação do agente

Somente o que estiver DENTRO desta pasta pode ser lido e modificado pelo agente.

Coloque aqui o projeto alvo (código, testes e os scripts que o verificador chama).
O loop não traz projeto de exemplo de propósito: cada alvo tem sua métrica e seus comandos.

- Ajuste `program.md` (escopo e critérios) e `config_loop.json` (comandos e métrica).
- Tudo aqui pode ser alterado e revertido a cada iteração. Use Git para ter pontos de retorno.
- Não coloque segredos (`.env`, chaves, credenciais) aqui.
