# Loop Program — contrato do agente

> Este arquivo é o CONTRATO. Só o humano altera.
> Os números ficam em `baseline.json`; comandos e leitura da métrica, em `config_loop.json`.
> Enquanto restar um campo entre `<...>`, o ciclo não começa.

## OBJETIVO

<Uma frase: o que deve melhorar neste sistema e a partir de onde. Ex.: reduzir o tempo
médio de resposta do relatório de 2,4 s para no máximo 2,1 s.>

## BASELINE E META

- Fonte dos números: `baseline.json` (valor inicial, melhor valor, meta).
- Meta: <ex.: melhorar 10% em relação ao valor inicial>.

## ARQUIVOS PERMITIDOS (o agente só mexe aqui)

- `workspace/**`

## ARQUIVOS PROIBIDOS

- Qualquer caminho fora de `workspace/`
- `.env`, segredos, credenciais
- `.github/**`, `.githooks/**`, `docs/**` e os arquivos do próprio loop

## COMANDOS DE VERIFICAÇÃO (obrigatórios)

- Fonte de máquina: `config_loop.json` -> `verificacao.comandos` (não duplicar aqui).
- Exemplo: `python -m pytest -q` e `python -m ruff check .`

## MÉTRICA PRINCIPAL

- Fonte de máquina: `config_loop.json` -> `metrica` (nome, unidade, direção, comando e regex).
- Direção: `menor_melhor` ou `maior_melhor`.

## CRITÉRIO DE ACEITE

- Todos os comandos de verificação passam; E
- A métrica principal melhora em relação ao melhor valor registrado.

## CRITÉRIO DE REJEIÇÃO

- Qualquer comando falha; OU
- A métrica fica igual ou pior.

## POLÍTICA DE MUDANÇA

- Uma hipótese por iteração.
- Diff pequeno (menos de 50 linhas).
- Reverter imediatamente o que for rejeitado.
- Registrar cada iteração no `log.md`.

## LIMITES DE PARADA

- Máximo de iterações e de rejeições seguidas: `config_loop.json` -> `limites`.
- Parada antecipada: meta atingida ou falta de hipóteses plausíveis.
