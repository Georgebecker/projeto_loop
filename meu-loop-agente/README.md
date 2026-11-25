# Motor do Loop Engineering

O agente lê o contrato, propõe **uma** mudança, testa, mede e decide. Aqui vivem o contrato,
a configuração de máquina, o histórico e a ferramenta que mede. O código do projeto alvo fica
em [`workspace/`](workspace/).

## Mapa

| Arquivo / pasta | Quem escreve | Para que serve |
|---|---|---|
| `program.md` | você | Contrato: objetivo, escopo, critérios e limites. |
| `config_loop.json` | você | O contrato em formato de máquina: comandos, métrica e limites. |
| `system_prompt.md` | você / IA | Como o agente se comporta. |
| `log.md` | o agente | Uma entrada por iteração: hipótese, métricas e decisão. |
| `baseline.json` | o verificador | Valor inicial, melhor valor e progresso. |
| `workspace/` | o agente | Único lugar onde o código do alvo pode ser alterado. |
| `outputs/` | o verificador | Relatórios e medições de cada iteração. |
| `verificar_iteracao.py` | ferramenta | Roda os comandos, mede, compara e sugere a decisão. |

## Um ciclo

```mermaid
flowchart TD
    A[Ler contrato, log e baseline] --> B[Formular UMA hipotese]
    B --> C[Aplicar mudanca pequena no workspace]
    C --> D[Rodar o verificador]
    D -->|comando falhou| R[Rejeitar e reverter]
    D -->|tudo passou| E[Medir a metrica]
    E -->|melhorou| F[Aceitar e atualizar baseline]
    E -->|igual ou pior| R
    F --> G[Registrar no log.md]
    R --> G
    G --> A
```

## Comandos

```powershell
python meu-loop-agente/verificar_iteracao.py estado                 # situacao atual
python meu-loop-agente/verificar_iteracao.py medir --definir-baseline
python meu-loop-agente/verificar_iteracao.py verificar --hipotese "troquei X por Y"
python meu-loop-agente/verificar_iteracao.py registrar --decisao ACEITO --hipotese "troquei X por Y"
```

`verificar` roda os comandos, mede a métrica, compara com `baseline.json`, grava
`outputs/iteracao_*/relatorio.json` e sugere a decisão. Saída: `0` = candidato a ACEITO,
`2` = candidato a REJEITADO, `1` = erro de configuração.

## Como adaptar

Troque apenas `program.md` e `config_loop.json`. Exemplo para um projeto Python:

```json
{
  "verificacao": {
    "diretorio_de_trabalho": "workspace",
    "comandos": ["python -m pytest -q", "python -m ruff check ."],
    "parar_no_primeiro_erro": true,
    "timeout_segundos": 900
  },
  "metrica": {
    "nome": "Tempo medio do relatorio",
    "unidade": "ms",
    "direcao": "menor_melhor",
    "comando": "python scripts/medir_tempo.py",
    "regex": "tempo medio: ([0-9.,]+) ms",
    "grupo": 1
  }
}
```

Regra da métrica: `comando` imprime o número e `regex` o extrai em **um** grupo de captura.
A meta percentual fica em `baseline.json` -> `meta_percentual`.

## Segurança

- Uma hipótese por iteração, diff pequeno.
- Commit antes de cada ciclo: reverter é `git checkout -- .`.
- Nunca tocar em `.env`, segredos ou caminhos fora de `workspace/`.
- Parar após 3 falhas de verificação seguidas e reportar.
- Sem emojis nos arquivos e nas saídas deste diretório (console do Windows).

## Próximo passo

Modo autônomo: um runner que chama a API do DeepSeek usando `config_loop.json` -> `agente`
e roda o ciclo sem o chat, com `DEEPSEEK_API_KEY` na variável de ambiente. Hoje o ciclo roda
com o agente do chat.
