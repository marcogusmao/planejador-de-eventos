# MUTAÇÃO — resultado da última rodada (gerado)

> **Não edite este arquivo à mão.** Ele é gerado por `node scripts/mutacao.mjs` e
> reescrito por inteiro a cada rodada. O que precisa SOBREVIVER a uma re-rodada — o
> julgamento datado de cada sobrevivente — mora em **`MUTACAO-JULGAMENTOS.md`**, que é
> escrito à mão e versionado; este gerador só o LÊ e cruza. O ponto de parada do
> rodízio mora em `MUTACAO-ESTADO.json` — e, na esteira semanal, a cópia que vale é a da
> ramificação `mutacao/estado`, não a da `main` (Marco, 05/10/2026).
>
> **O que a bateria faz:** aplica mutações mínimas e determinísticas (trocar `+` por
> `-`, `*` por `/`, `>` por `>=`, `<` por `<=`, `===` por `!==`, `Math.round` por
> `Math.floor`) nos módulos de cálculo e de dado salvo, UMA de cada vez, e roda a
> suíte inteira para ver se algum teste morre.
>
> **Como rodar de novo:**
>
>     node scripts/mutacao.mjs             # rodada normal
>     node scripts/mutacao.mjs --simular   # só mostra o que SERIA exercitado
>
> **Rodízio:** cada rodada exercita pontos que ainda NÃO foram exercitados. O que já
> rodou fica em `MUTACAO-ESTADO.json`; quando o universo inteiro fecha, o ciclo
> reinicia. Duas rodadas seguidas nunca medem o mesmo conjunto.
>
> **Três estados, nunca dois.** `MORTA` = algum teste gritou. `SOBREVIVEU` = a suíte
> rodou inteira e passou (buraco de rede). **`ERRO`** = a suíte não chegou a medir
> (ambiente, tempo esgotado no canário, coleta parcial) — e ERRO **nunca** conta como
> morta. **`MORTA-POR-TRAVAMENTO`** é a única ponte (Marco, 12/08/2026): a suíte TRAVOU
> só com a mutação, o canário limpo dos dois fusos passou na mesma rodada e o teto é
> pelo menos 2× a duração dele — app congelado é comportamento observável. Uma
> rodada com qualquer ERRO sai VERMELHA: código de saída 1. Sobrevivente sem
> julgamento sai com código 2. Verde só quando tudo foi medido e todo sobrevivente
> tem julgamento datado.
>
> **Dois fusos.** Toda mutação roda em `TZ=UTC`; quem sobrevive roda DE NOVO em
> `TZ=America/Sao_Paulo`. Morta em qualquer um dos dois é morta; `SOBREVIVEU` significa
> "sobreviveu nos DOIS". A confirmação custa quase nada porque quase tudo morre no
> primeiro fuso — e fecha a exigência da casa de não medir num fuso só.
>
> **Canário.** Antes de mutar qualquer coisa, a suíte roda LIMPA nos dois fusos. Se ela
> não passa, a rodada morre ali e diz que não mediu nada, em vez de devolver nota
> máxima com o ambiente quebrado.
>
> **Nunca toca o working tree real.** Toda mutação acontece dentro de um `git worktree`
> temporário e isolado (checkout separado do mesmo histórico, numa pasta fora do
> repositório — por padrão `os.tmpdir()`, ajustável com `MUTACAO_TMPDIR`). Uma
> armadilha de saída (SIGINT/SIGTERM/SIGHUP/SIGQUIT/exceção/fim) remove o worktree mesmo se a
> bateria for interrompida no meio, e a impressão digital de `src/` é conferida antes
> e depois: se divergir, a rodada morre com erro alto.
>
> **A bateria enxerga o HEAD COMMITADO, não o working tree:** o worktree destacado nasce
> de `HEAD`, então teste novo ainda não commitado NÃO conta para matar mutação — commite
> o teste e re-rode. (Pegadinha vivida em 21/07/2026: dois testes-de-matar recém-escritos
> "não mataram nada" até serem commitados.)
>
> **Sobrevivente não é para consertar aqui.** Fórmula é portão do Marco (princípios 1 e 8
> do CLAUDE.md) — este relatório LISTA buracos de rede; a decisão do que fazer com cada
> um é de quem lê, e o registro dessa decisão vai para `MUTACAO-JULGAMENTOS.md`.

Rodada **nº 3** · ciclo **1** · commit `22b312f` · 2026-12-07 23:09:28 (UTC) · tempo: **30min 39s**.

## Cobertura — o rodízio

Universo de pontos de mutação: **452**. Já exercitados antes desta rodada (ciclo 1): **20**. Exercitados com veredito agora: **20**. Faltam **412** para fechar o ciclo — cerca de **21** rodada(s) no ritmo de 20 por rodada.

| Arquivo | Candidatos | Cobertos antes | Nesta rodada | Cobertos depois |
|---|---:|---:|---:|---:|
| src/lib/calc.js | 101 | 2 | 2 | 4 |
| src/lib/fechamento.js | 27 | 2 | 2 | 4 |
| src/lib/planoFinanceiro.js | 71 | 2 | 2 | 4 |
| src/lib/dre.js | 4 | 2 | 2 | 4 |
| src/lib/comparacaoCustos.js | 39 | 2 | 2 | 4 |
| src/lib/receitaLiquida.js | 4 | 2 | 2 | 4 |
| src/lib/precoLote.js | 5 | 2 | 2 | 4 |
| src/lib/simulador.js | 4 | 2 | 2 | 4 |
| src/lib/historico.js | 7 | 1 | 1 | 2 |
| src/lib/protecao.js | 30 | 1 | 1 | 2 |
| src/lib/storage.js | 67 | 1 | 1 | 2 |
| src/lib/migracao.js | 93 | 1 | 1 | 2 |
| **Total** | **452** | **20** | **20** | **40** |

## Resultado

**18 MORTAS** (algum teste gritou) · **2 SOBREVIVERAM** (nenhum teste gritou) · **0 ERROS** (não chegou a medir).

Linha de base do canário: **4274 testes** coletados na suíte limpa. Toda rodada abaixo que "passou" com menos testes que isso foi classificada como ERRO, não como sobrevivência.

## SOBREVIVENTES

2 mutação(ões) não fizeram nenhum teste falhar, em nenhum dos dois fusos. Cada uma é um buraco de rede: uma dessas contas pode ficar errada em produção sem nenhum teste avisar.

### ⚠ ACHADOS ABERTOS — 2 sobrevivente(s) SEM julgamento

Estes não têm decisão registrada em `MUTACAO-JULGAMENTOS.md`. Enquanto estiverem assim, a bateria sai com código 2. Julgar é escrever no arquivo à mão: EQUIVALENTE (a mutação não muda comportamento observável), QUASE-EQUIVALENTE (só diverge numa fronteira de medida zero), TESTE-FALTANDO (é buraco real — escreva o teste) ou ACEITO-COM-RISCO (decisão datada de quem pode decidir).

#### `dre.js:57` — > → >=

```js
const sinal = v > 0 ? '+' : '−'
```

O que muda: Um limite estrito ("maior que") passa a incluir o valor exatamente igual ao limite. Um caso de borda que antes caía de um lado passa a cair do outro.

#### `comparacaoCustos.js:182` — + → -

```js
const emCentavos = (v) => Math.round(num(v) * 100) / 100 + 0
```

O que muda: Uma soma vira subtração nesta conta. O resultado passa a sair errado pelo dobro do termo somado, na direção contrária.

## Tabela completa desta rodada

| Arquivo | Linha | Mutação | Resultado | Fuso do veredito | Teste que matou (1º que falhou) |
|---|---:|---|---|---|---|
| calc.js | 20 (3º de 3) | `=== → !==` | MORTA | UTC | src/components/App.fio.test.jsx > App — o fio até o CÁLCULO (o número da tela é o do módulo puro) > o card da Home mostra o lucro realista que computeCenarios devolve |
| calc.js | 21 | `=== → !==` | MORTA | UTC | src/components/App.fio.test.jsx > App — o fio até o CÁLCULO (o número da tela é o do módulo puro) > o card da Home mostra o lucro realista que computeCenarios devolve |
| fechamento.js | 145 | `- → +` | MORTA | UTC | src/lib/acuracia.test.js > acuraciaAgregada — contas à mão > um evento: médias = os desvios do próprio evento (+10% A&B, −10% Artístico, bilheteria −10%) |
| fechamento.js | 145 | `* → /` | MORTA | UTC | src/lib/acuracia.test.js > acuraciaAgregada — contas à mão > um evento: médias = os desvios do próprio evento (+10% A&B, −10% Artístico, bilheteria −10%) |
| planoFinanceiro.js | 120 | `< → <=` | MORTA | UTC | src/lib/planoFinanceiro.test.js > conferência do emissor — meio centavo CRAVADO já é divergência > meio centavo A MAIS do que a tela: vira alerta e a linha NÃO entra no arquivo |
| planoFinanceiro.js | 142 | `=== → !==` | MORTA | UTC | src/lib/planoFinanceiro.test.js > DECISÃO 2 do Marco (20/07/2026) — ajuste de custo do cenário realista > −20%: mesmo arquivo cru, e o aviso diz que ele manda MAIS dinheiro que a tela |
| dre.js | 57 | `> → >=` | SOBREVIVEU | UTC e America/Sao_Paulo | — |
| dre.js | 58 | `=== → !==` | MORTA | UTC | src/lib/comparacaoCustos.test.js > as linhas travadas (contingência, ajuste, total) seguem o arredondamento do DRE > ajuste de −R$ 50,50 (−0,5% sobre R$ 10.100): o DRE escreve − R$ 50,50 e a comparação, em reais, −51 |
| comparacaoCustos.js | 182 | `+ → -` | SOBREVIVEU | UTC e America/Sao_Paulo | — |
| comparacaoCustos.js | 211 | `- → +` | MORTA | UTC | src/lib/comparacaoCustos.test.js > achado 2 — o limite por linha é o DECLARADO, e a coluna segue fechando > REPRO A — a linha em piso+3 (R$ 2,10) some: Marketing volta para perto da verdade |
| receitaLiquida.js | 44 | `* → /` | MORTA | UTC | src/components/App.fio.test.jsx > App — o fio até o CÁLCULO (o número da tela é o do módulo puro) > o card da Home mostra o lucro realista que computeCenarios devolve |
| receitaLiquida.js | 45 | `- → +` | MORTA | UTC | — |
| precoLote.js | 20 | `- → +` | MORTA | UTC | src/components/ReportView.bilheteriaDoCenario.test.jsx > ReportView — a coluna Receita cala quando não pode provar o que promete (26/07/2026) > sumindo a de receita, entra a capacidade COM DESCONTO — e ela bate com efetivo × qtd |
| precoLote.js | 24 | `* → /` | MORTA | UTC | src/lib/precoLote.test.js > paridade com as expressões antigas do JSX > caso 0 da grade |
| simulador.js | 41 | `=== → !==` | MORTA | UTC | src/components/PresentationMode.test.jsx > PresentationMode — canário 2: "Aplicar ao evento" não pode ser silencioso > mexer num slider e clicar Aplicar CHAMA update (o handler lê o rascunho FRESCO) |
| simulador.js | 54 | `=== → !==` | MORTA | UTC | src/components/barNoSimulador.fio.test.jsx > os três sliders de cenário não regridem > o botão de voltar ao padrão avisa que NÃO mexe no bar |
| historico.js | 99 | `> → >=` | MORTA | UTC | src/lib/historico.test.js > pilha de desfazer — o básico > histórico novo não tem o que desfazer nem refazer |
| protecao.js | 78 | `- → +` | MORTA | UTC | src/lib/lixeiraNadaEmSilencio.test.js > proximoDescarteDaLixeira — o aviso que vem ANTES > lixeira cheia: diz quem vai ser expulso na próxima exclusão |
| storage.js | 99 (1º de 2) | `=== → !==` | MORTA | UTC | src/lib/quarentenaCopiaUnica.test.js > quarentena — o MESMO conteúdo ilegível guarda UMA cópia só > fechar o app à noite e reabrir de manhã não faz uma segunda cópia do mesmo bruto |
| migracao.js | 130 (2º de 2) | `=== → !==` | MORTA | UTC | src/lib/migracao.test.js > migrarEvento (Sessão H — campo opcional financeiro) > vínculo válido é preservado por inteiro (carimbos incluídos) |

## Avisos da ferramenta (nada falha em silêncio)

**Problemas em `MUTACAO-JULGAMENTOS.md`:**

- `MUTACAO-JULGAMENTOS.md` não existe na raiz do repositório. Sem ele, qualquer sobrevivente conta como achado aberto (o que está correto, mas provavelmente não é o que você queria).

## Histórico das rodadas (acumulado, de `MUTACAO-ESTADO.json`)

| Rodada | Quando | Commit | Ciclo | Exercitadas | Mortas | Sobreviveram | Erros |
|---:|---|---|---:|---:|---:|---:|---:|
| 1 | 2026-11-23 21:49:24 (UTC) | `22b312f` | 1 | 20 | 19 | 1 | 0 |
| 2 | 2026-11-30 22:14:22 (UTC) | `22b312f` | 1 | 0 | 0 | 0 | 1 |
| 3 | 2026-12-07 23:09:28 (UTC) | `22b312f` | 1 | 20 | 18 | 2 | 0 |

## Onde esta bateria roda sozinha

O Marco decidiu em **25/07/2026** (item 13 do `DECISOES-MARCO-H4.md`) que esta bateria roda
em **agendamento semanal**, não a cada envio. O passo existe desde 27/07/2026:
`.github/workflows/mutacao-semanal.yml`, toda segunda às 09:00 UTC, mais o botão de rodar
agora. **Quem manda no comportamento é aquele arquivo** — o cabeçalho dele explica o que cada
código de saída faz com o trabalho (1 fica vermelho; 2 fica verde com aviso). Este texto não
repete o passo a passo de propósito: a versão anterior descrevia um workflow "que ainda falta
criar" dois meses depois de ele existir.

**O ponto de parada não depende do pull request** (Marco, 05/10/2026, por questionário: o
rodízio guarda o ponto de parada na ramificação `mutacao/estado`; risco aceito: o estado
verdadeiro mora fora da main). O workflow lê o `MUTACAO-ESTADO.json` de lá antes da rodada e
grava o novo lá depois. O pull request semanal é só a página do relatório.

