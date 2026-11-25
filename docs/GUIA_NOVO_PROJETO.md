# Criar um novo projeto a partir desta base

> Todo projeto novo nasce do `projeto_loop`, igual — só muda o nome.

## Um comando

```powershell
cd D:\Projetos\projeto_loop
powershell -ExecutionPolicy Bypass -File scripts\criar_projeto_base.ps1 -Nome projeto_x -Venv
```

O script copia a base para `D:\Projetos\<nome>`, troca o nome nos textos, inicia o git, ativa
os ganchos, faz o commit inicial e (com `-Venv`) cria o ambiente virtual.

Parâmetros: `-Nome` (obrigatório) · `-Titulo "Nome Bonito"` · `-Destino` (padrão `D:\Projetos`) · `-Venv`.

## O que vai junto

Tudo o que é versionado: `README.md`, `LICENSE`, `.gitignore`, `.gitattributes`,
`.env.example`, `.githooks/`, `.github/`, `docs/`, `meu-loop-agente/` e `requirements.txt`.
O `.env` fica só na sua máquina — o `.gitignore` e os ganchos bloqueiam o envio.

## Conferência (30 segundos)

```powershell
git log --oneline -1
git ls-files | findstr /i ".env"   # só pode aparecer .env.example
git config core.hooksPath          # esperado: .githooks
```

Depois edite `meu-loop-agente/program.md` e `config_loop.json` e coloque o alvo em
`meu-loop-agente/workspace/`.
