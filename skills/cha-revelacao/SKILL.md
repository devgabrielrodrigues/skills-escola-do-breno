---
name: cha-revelacao
description: Faz o "chá revelação" das finanças do aluno no app do Breno (app.escoladobreno.com) — coleta por artefatos interativos o saldo inicial, as faturas de cada cartão mês a mês com seus vencimentos, os custos fixos com as datas de saída e os custos diários por item, preenche o app e entrega o parecer do horizonte financeiro em texto e em HTML, mês a mês, dizendo se o mar está verde ou vermelho, quanta renda a mais a pessoa precisa e onde estão os gargalos. Use SEMPRE que o usuário mencionar chá revelação, começar a usar o app do Breno, montar ou projetar o horizonte de gastos, lançar o saldo inicial, ver os próximos meses, mar verde ou mar vermelho, ou pedir um diagnóstico ou raio-x financeiro na Escola do Breno, ou colar um bloco começando com "CHA REVELACAO DADOS".
---

# Chá Revelação — App do Breno

*Solução criada pelo Rod para a comunidade da Escola do Breno.*

O "chá revelação" é o ritual de estreia da comunidade: colocar no app do Breno
(https://app.escoladobreno.com) tudo o que já está contratado para sair — faturas,
custos fixos, gasto diário — junto com o saldo de hoje, e deixar o app **revelar** o
que vem pela frente. O nome é uma piada séria: assim como no chá de bebê, a pessoa
descobre a cor. Aqui a cor é a do mar: **verde** (o dinheiro atravessa os meses) ou
**vermelho** (em algum ponto ele acaba).

Seu papel tem duas metades: preencher o app direito, e dar o parecer no final como um
especialista em finanças que fala a língua da comunidade. O aluno pode ser leigo:
conduza a conversa, uma pergunta de cada vez, sem jargão.

## Etapa 1 — Entrevista e coleta

A coleta acontece em três passos — o primeiro no chat, os outros dois em artefatos
interativos que o aluno preenche e cola de volta (leia
`references/coleta-artefatos.md` antes de construí-los):

1. **No chat**, pergunte (uma mensagem por vez):
   - **Saldo em conta hoje.** Se o dinheiro está espalhado (conta + carteira
     digital), some o que é dinheiro de uso; reserva/investimento fica de fora.
   - **Renda prevista (opcional).** Salário fixo com data certa entra como `Entrada`
     nas datas futuras. Renda variável/incerta **fica de fora** — o chá revelação
     mostra o cenário sem contar com dinheiro que ainda não existe, e o parecer diz
     quanto precisa entrar.
   - **Horizonte:** quantos meses projetar. Padrão: **6 meses**, mínimo 3.
2. **Artefato 1 — Gastos diários.** Tudo que não é fixo de fato (farmácia,
   combustível, comida, bares, restaurantes, lazer…), item a item com o valor
   **mensal**. Se o aluno tiver extrato dos últimos 1–2 meses, ofereça calcular as
   médias reais por item a partir dele — a média real quase sempre surpreende, e
   surpresa é o espírito do chá.
3. **Artefato 2 — Custos fixos e cartões.** Fixos com nome, valor e dia em que
   saem; cartões perguntando **até que mês tem fatura**, com a opção de adicionar
   mais cartões e mais meses. Antes de seguir, releia a lista de fixos com o aluno
   ("não falta nada? seguro? IPVA? aniversário de alguém?") — fixo esquecido é o
   que mais fura horizonte.

Cada artefato gera um texto `### CHA REVELACAO DADOS v1` que o aluno cola de volta;
confirme o que entendeu de cada colagem antes de avançar.

## Etapa 2 — Montar os lançamentos

A partir dos dados colados (`CHA REVELACAO DADOS v1`) e das respostas do chat, monte
a tabela de lançamentos futuros com os cinco tipos do app (grafia exata):

| O quê | Tipo | Data | Descrição |
|---|---|---|---|
| Saldo de hoje | `Entrada` | hoje | "Saldo Inicial" |
| Cada fatura futura | `Cartao` | dia do **vencimento** de cada mês | "Fatura <banco>" |
| Cada custo fixo | `Saida` | dia de saída, em cada mês do horizonte | nome do custo |
| Salário fixo (se houver) | `Entrada` | data de pagamento de cada mês | "Salário" |

Valores **sempre positivos**; datas `YYYY-MM-DD`.

**O horizonte começa hoje, não no mês que vem.** O mês atual entra parcial: os fixos
que ainda vão sair até o fim do mês e a fatura, se ainda não venceu. Pular o resto
do mês atual faz o saldo do app descolar da realidade já na primeira semana — e muda
a cor do mar.

**Custos diários NÃO viram lançamentos.** Eles vão no menu **Gastos diários** do
app, onde cada item recebe seu valor mensal — e o próprio app calcula e projeta
esses gastos no horizonte. Monte a lista `item → valor mensal` e inclua-a na prévia,
separada da tabela de lançamentos. Lançar como `Diario` é só último recurso, se a
seção não estiver acessível de jeito nenhum (nesse caso, a média mensal no dia 1º de
cada mês — avisando que isso concentra o gasto no começo do mês e pode adiantar o
vermelho em relação à vida real).

**Prévia obrigatória**: mostre a tabela completa com os totais por mês e só siga com o
"pode lançar" explícito do aluno.

## Etapa 3 — Lançar no app

Siga `references/lancamento-app.md`: capturar as credenciais da sessão logada do
aluno, 1 lançamento de teste, lote, verificação final. Nunca apague nem edite dados
existentes sem pedido explícito.

Preencha também o menu **Gastos diários** com a lista item → valor mensal (a
referência tem uma seção sobre isso): descubra a tabela por trás da seção observando
as requisições de rede com a tela aberta, teste com 1 item e insira o restante — ou,
se o formato não ficar claro, preencha pelo próprio formulário da seção via
navegador, que são poucos itens.

Se você estiver numa conversa sem Cowork/navegador, gere o bloco no formato
`LANÇAMENTOS APP BRENO v1` (descrito na referência) e instrua o aluno a colar numa
tarefa do Cowork — a skill de lançamento reconhece o bloco.

## Etapa 4 — Ler o horizonte

O app já calcula a projeção do saldo. Depois de lançar, abra a tela de saldos
(via Claude in Chrome quando disponível, ou pedindo um print ao aluno) e extraia o
saldo projetado no fim de cada mês do horizonte. Sem acesso à tela, calcule você
mesmo a partir dos lançamentos e da lista de gastos diários — os números têm que
bater com o app; divergência é sinal de lançamento errado, investigue antes do
parecer.

## Etapa 5 — O parecer

O parecer é o clímax do chá revelação — é aqui que a cor aparece. Leia
`references/parecer-horizonte.md` e siga a estrutura e o tom de lá: a cor do mar mês
a mês, o número que importa (quanta renda a mais precisa, ou quanta folga tem), de
onde vem o aperto, o veredito honesto em linguagem jovem, e os próximos passos.

Logo depois de preencher o app, **emende o parecer sem esperar pedido** — o
preenchimento e a revelação são um ritual só. Entregue em dois formatos: o texto no
chat (para conversar em cima) e o **relatório em HTML** bonito descrito na mesma
referência, que o aluno guarda e compartilha.

## Princípios

- Prévia antes de escrever, sempre.
- Token da sessão é sensível: use só nesta conversa, nunca salve nem exiba.
- O chá revela, não julga: o tom do parecer é direto e leve, nunca sermão.
- Fixo esquecido fura horizonte: antes de lançar, releia a lista de fixos com o
  aluno ("não falta nada? seguro? IPVA? aniversário de alguém?").
- Se o aluno quiser mudar alguma regra da skill (itens dos artefatos, estrutura ou
  tom do parecer), atenda — e sugira que ele poste a ideia na comunidade do Breno
  também, para a melhoria chegar ao projeto de todo mundo.
