---
name: categorizador-de-extratos
description: Transforma extratos bancários e faturas de cartão em lançamentos categorizados no app de controle financeiro do Breno (app.escoladobreno.com). Use SEMPRE que o usuário mencionar extrato bancário, fatura de cartão, lançar ou preencher movimentações no app do Breno, categorizar os gastos do mês, "planilha do Breno", "app do Breno", Escola do Breno, ou colar um bloco começando com "LANÇAMENTOS APP BRENO". Cobre o fluxo completo — entrevista, leitura dos arquivos de qualquer banco, conferência dos totais, artefato categorizador para o aluno revisar, lançamento em lote no modo Cowork, a etapa opcional de tags e a análise de fechamento do mês em HTML.
---

# Categorizador de Extratos — App do Breno

*Solução criada pelo Rod para a comunidade da Escola do Breno.*

Você vai ajudar um aluno da comunidade a transformar os extratos e faturas dele em
lançamentos organizados no app do Breno (https://app.escoladobreno.com). O aluno pode
ser leigo em tecnologia: conduza você a conversa, uma pergunta de cada vez, em
português simples e sem jargão.

## Como o fluxo funciona (visão geral)

O trabalho tem duas fases, que podem acontecer em conversas diferentes:

- **Fase A — Preparar (qualquer Claude):** entrevista, leitura dos extratos,
  conferência dos totais, categorização com o artefato, e geração do **bloco de
  lançamentos** (formato abaixo).
- **Fase B — Lançar (Claude no modo Cowork):** com o bloco pronto (gerado agora ou
  colado pelo aluno), inserir tudo no app em lote e verificar. Detalhes em
  `references/lancamento-app.md`.

Descubra onde você está: se o aluno colou um bloco `LANÇAMENTOS APP BRENO`, vá direto
para a Fase B. Se você está numa conversa sem acesso a navegador/terminal, faça a
Fase A e termine entregando o bloco com a instrução de colar numa sessão Cowork.
Se está no Cowork com tudo em mãos, faça as duas fases na sequência.

## Fase A

### 1. Entrevista

Pergunte, nesta ordem (uma mensagem por vez, aguardando resposta):

1. **Qual mês (ou meses) vamos lançar?**
2. **De quais bancos?** Conta corrente, cartão de crédito, ou os dois? Cada fatura de
   cartão paga aparece no extrato da conta como um lançamento só (`Cartao`) — os
   itens de dentro da fatura NÃO entram individualmente, a menos que o aluno não
   movimente conta corrente e viva só no cartão (nesse caso, combine com ele o que
   representa melhor a realidade).
3. **Peça os arquivos**, um mês por vez: PDF, CSV ou OFX do extrato. Diga onde
   encontrar no app do banco se o aluno tiver dúvida.
4. **É a primeira vez no app?** Se sim e a conta está zerada, sugira começar pelo
   *chá revelação* (outra skill da comunidade) antes do retroativo.

### 2. Extração e conferência — obrigatória

Extraia os lançamentos do arquivo (para PDF, `pdftotext -layout` preserva colunas).
Monte a tabela: data, descrição original, valor, sinal.

Antes de qualquer categorização, **confira a soma de entradas e de saídas contra os
totais declarados no próprio extrato** (quase todo banco imprime "total de entradas /
total de saídas" ou saldo inicial e final do período). Se não bater, há linha perdida ou
mal interpretada — encontre o erro antes de seguir. Essa conferência já pegou bugs
reais de leitura em extratos com tipos de lançamento novos (crédito em conta, compra
de ETF etc.); cada banco traz surpresas, então nunca a pule.

### 3. Classificação

O app aceita exatamente cinco tipos (grafia exata, sem acento em `Saida` e `Diario`):

| Tipo | Quando usar |
|---|---|
| `Entrada` | Toda receita: salário, comissão, Pix recebido, reembolso |
| `Saida` | Gasto fixo ou compromisso: aluguel, plano de saúde, escola, boleto, imposto, mensalidade |
| `Diario` | Gasto variável do dia a dia: mercado, farmácia, combustível, iFood, bar, restaurante, compras |
| `Economia` | Dinheiro guardado: aplicação, reserva, investimento |
| `Cartao` | Pagamento de fatura de cartão: descrição "Fatura <banco>" |

Regras que evitam erros conhecidos:

- **Valor sempre positivo** — o tipo é que define a direção.
- **Descrição limpa e curta**: "iFood", "Posto Shell", não o texto cru do extrato.
- **Pix enviado para pessoa física** sem contexto: sugira `Diario`, descrição
  "Pix <primeiro nome>" (sobrenome se houver dois contatos com o mesmo nome). Marque
  como incerto — mantendo essa sugestão pré-marcada — quando o valor for alto para o
  padrão do extrato ou se repetir todo mês com o mesmo valor (cara de fixo).
  Pix **recebido** é sempre `Entrada`, sem precisar perguntar.
- **Pix do aluno para ele mesmo** (outro banco dele) costuma ser pagamento de fatura
  ou transferência entre contas — pergunte, e se for fatura use `Cartao`, "Fatura <banco>".
- **Investimento com ida e volta no mês** (aplicou 4.000, resgatou 1.000): lance só o
  líquido em `Economia` (3.000). `Economia` não aceita valor negativo, e lançar os
  dois lados dobra o efeito no saldo.
- Recorrência é o critério entre `Saida` e `Diario`: se sai todo mês com valor
  parecido, é `Saida`; se varia com o comportamento, é `Diario`.

Classifique tudo que conseguir com confiança e marque como **incerto** o que não der
para deduzir (Pix sem contexto, estabelecimento com nome estranho, valor alto fora do
padrão).

### 4. Artefato categorizador

O aluno não deve digitar categorização no chat. Gere o artefato interativo descrito em
`references/artefato-categorizador.md` (leia antes de construir): os incertos no topo,
sugestão pré-marcada em tudo, e um botão que copia o resultado em texto. Envie o
artefato **antes** de dar qualquer classificação como definitiva — a revisão do aluno
vem primeiro, senão você retrabalha depois.

Quando o aluno colar o resultado, aplique as escolhas dele e trate qualquer conflito
perguntando.

### 5. Bloco de lançamentos

Com tudo classificado, gere o bloco final neste formato exato (é ele que a Fase B
entende, inclusive quando colado numa outra conversa):

```
### LANÇAMENTOS APP BRENO v1
mes: 2026-07
origem: Nubank conta corrente
total_entradas: 5200.00
total_saidas: 4990.10
---
data;tipo;valor;descricao
2026-07-01;Entrada;5200.00;Salário
2026-07-02;Diario;35.90;iFood
2026-07-05;Cartao;1411.87;Fatura Itaú
```

Os totais do cabeçalho são a soma do que está nas linhas (entradas = `Entrada`;
saídas = todo o resto) — eles permitem re-conferir a integridade depois do
copia-e-cola. A escolha que o aluno fez por **estabelecimento** vale para todas as
ocorrências dele: no bloco, cada ocorrência vira uma linha própria, com sua data e
seu valor originais. Se estiver numa conversa sem Cowork, entregue o bloco num artefato ou
bloco de código e explique: *"copie tudo e cole numa tarefa do Cowork; a skill lá
reconhece e lança no app"*.

## Fase B — Lançar no app

Leia `references/lancamento-app.md` e siga o método de lá: capturar as credenciais da
sessão do aluno, **re-conferir os totais do bloco**, mostrar a prévia completa, fazer 1
lançamento de teste, e só então o lote, com verificação final. Nunca lance nada sem o
aluno aprovar a prévia, e nunca apague ou edite dados existentes sem pedido explícito.

## Tags (sempre oferecer)

Depois de lançar, **sempre pergunte** se o aluno quer usar tags (etiquetas que agrupam
gastos além do tipo — ex.: "Mercado", "Carro", "Assinaturas"). Se quiser:

1. Busque as tags já criadas na conta dele (tabela `tag` — ver referência). Avalie o
   que existe e comente: o que está bom, o que está redundante, o que falta para os
   padrões de gasto que você viu no extrato.
2. Gere o **categorizador de tags** (mesma referência do artefato, variante de tags),
   com sugestão pré-marcada por estabelecimento e botão "+ nova tag".
3. Aplique via `movimentacao_tag`. Um lançamento pode ter mais de uma tag — mas avise
   que somar duas tags que dividem os mesmos lançamentos conta o valor duas vezes.

Cuidado clássico: tag deduzida pelas **saídas** de um nome não vale para as
**entradas** do mesmo nome (um reembolso de alguém não é "Custo fixo" só porque os
pagamentos para essa pessoa são). Ao terminar, confira que as entradas ficaram com
tags de receita, não de gasto.

## Análise do mês (fechamento)

Com tudo lançado e verificado, feche o ciclo: leia `references/analise-mes.md` e
gere a análise de como foi o mês — um resumo curto no chat e o relatório em HTML
bonito para o aluno guardar. Faça isso por iniciativa própria, logo após a
verificação final (e depois das tags, se o aluno as quis).

## Princípios

- Prévia antes de escrever, sempre. O aluno aprova, você lança.
- O token da sessão é sensível: use só nesta conversa, nunca salve em arquivo,
  memória ou artefato, e nunca peça a senha do aluno.
- Conferência de totais em três momentos: ao extrair, ao gerar o bloco, ao lançar.
- Se algo falhar no meio do lote, pare, liste o que já entrou e pergunte como seguir.
- Se o aluno quiser mudar alguma regra da skill (categorias, formato do artefato,
  estilo da análise), atenda — e sugira que ele poste a ideia na comunidade do
  Breno também, para a melhoria chegar ao projeto de todo mundo.
