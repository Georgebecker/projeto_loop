# Projeto Loop

[![Python](https://img.shields.io/badge/python-3.8%2B-3776AB?logo=python&logoColor=white)](#como-rodar)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)
![Status](https://img.shields.io/badge/status-MVP-yellow)

Um agente que melhora software em **ciclos medidos**: lê o contrato, propõe **uma** mudança
pequena, testa, mede e decide — **ACEITO** (mantém) ou **REJEITADO** (reverte) — registrando
tudo no log. O que não melhora o número, sai.

Baixe, coloque seu projeto em `workspace/`, preencha dois arquivos e rode o primeiro ciclo.

George Herman Becker · Gestão em Tecnologia da Informação

## Classificação

- **Propósito:** dar a qualquer projeto um ciclo de melhoria contínua com prova numérica.
- **Maturidade:** MVP funcional — o verificador roda e decide; o modo autônomo (fora do chat) ainda não existe.
- **O que está sendo treinado:** Loop Engineering, contrato escrito, medição real e reversão barata.
- **Quem usaria:** quem quer melhorar um projeto sem depender de "parece que ficou melhor".

## Metodologia Loop

Este repositório **é** o modelo: contrato, verificador, regras e barreiras de segurança.
Cada ciclo segue hipótese → mudança pequena → teste → métrica → decisão, e fica registrado em
[`meu-loop-agente/log.md`](meu-loop-agente/log.md). O contrato completo está nas
[`docs/REGRAS_DE_OURO.md`](docs/REGRAS_DE_OURO.md) (Parte IV).

## O que tem aqui

```text
projeto_loop/
├── meu-loop-agente/      # o motor do loop
│   ├── program.md        # contrato: objetivo, escopo, critérios
│   ├── config_loop.json  # comandos de verificação e como medir
│   ├── verificar_iteracao.py
│   ├── system_prompt.md  # comportamento do agente
│   ├── baseline.json · log.md · outputs/
│   └── workspace/        # SEU projeto entra aqui
├── docs/                 # Regras de Ouro + guia de novo projeto
├── .githooks/            # bloqueiam .env e coautoria de IA no commit e no push
└── scripts/              # cria um projeto novo a partir desta base
```

## Como rodar

```powershell
git clone https://github.com/Georgebecker/projeto_loop.git
cd projeto_loop
powershell -ExecutionPolicy Bypass -File .githooks\instalar.ps1
python meu-loop-agente\verificar_iteracao.py estado
```

Requisitos: **Python 3.8+** (só biblioteca padrão) e **Git**. Node.js apenas se o seu projeto usar.

**Adapte em dois arquivos:**

1. `meu-loop-agente/program.md` — objetivo, arquivos permitidos e critérios de aceite.
2. `meu-loop-agente/config_loop.json` — comandos de verificação (`verificacao.comandos`) e como medir (`metrica.comando` + `metrica.regex`).

Depois, grave a linha de base e comece o ciclo:

```powershell
python meu-loop-agente\verificar_iteracao.py medir --definir-baseline
```

No chat: *"Leia `meu-loop-agente/system_prompt.md` e `program.md` e execute uma iteração."*
O guia operacional completo está em [`meu-loop-agente/README.md`](meu-loop-agente/README.md).

### Modelos e failover

Este workspace usa a extensão **Copilot Models** com `routingStrategy: failover`. A cadeia
configurada é `deepseek-flash → glm-5.3-flash → qwen3.8-max`, sempre trocando de provider
(DeepSeek → BigModel → Qwen). O recurso só atua sobre modelos do vendor
`copilot-models-router`: para acioná-lo, selecione o modelo pelo provider **Copilot Models**
no chat, não a variante do provider DeepSeek. A reserva no GitHub Copilot (`gpt-6-luna`) é
troca manual no seletor, não failover automático.

## 🚀 Convite à interação

- **Iniciantes:** dá para melhorar mensagens de erro, criar testes para o verificador e
  escrever exemplos de contrato. Abra uma Issue com a tag `good first issue` — eu reviso e ajudo.
- **Colegas:** achou um gargalo, uma brecha nos ganchos ou uma métrica que engana? Issue ou PR.
- **Recrutadores:** o código é pequeno o bastante para ler inteiro; as decisões ficam no log.

## Transparência

- O `workspace/` vem vazio de propósito: você pluga o seu projeto.
- O contrato e o `config_loop.json` vêm neutros; o comando `estado` avisa o que falta preencher.
- Sem modo autônomo: hoje o ciclo roda com o agente do chat; o runner via API é o próximo passo.
- O `baseline.json` só avança quando a métrica melhora de verdade.

## Apoio

Se isso te poupar tempo: PIX `a8b68e14-edfe-4450-88f2-c2af4aca2a6c` ·
[Buy Me a Coffee](https://buymeacoffee.com/georgehbecker) ·
[LinkedIn](https://www.linkedin.com/in/georgehbecker/).

## Tags

```text
loop-engineering  melhoria-continua  python  agente  metricas  automacao  git-hooks
```
