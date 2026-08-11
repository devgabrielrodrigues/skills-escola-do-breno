# Artefatos de coleta do chá revelação

O aluno não deve digitar listas no chat — ele preenche dois artefatos interativos, em
sequência, e cola de volta o texto que cada um gera. Construa cada artefato como HTML
de arquivo único, CSS e JS embutidos, **sem `localStorage`** (não funciona em
artefatos — guarde o estado em variáveis JS). Botões e campos grandes: o aluno pode
estar no celular. Visual limpo, zero jargão, com uma frase de contexto no topo
explicando o que preencher.

## Artefato 1 — Gastos diários

Coleta quanto o aluno gasta **por mês com cada coisa que não é fixa**.

- Itens comuns já listados, cada um com um campo de valor mensal (R$): Farmácia,
  Combustível, Comida/Mercado, Bares e restaurantes, Delivery/iFood, Lazer,
  Transporte por app, Compras. Campo vazio = item não se aplica (fica de fora).
- Botão **"+ adicionar item"** (nome + valor).
- Dica visível: *"não precisa ser exato — chuta a média dos últimos meses. Se você
  tiver extrato, o Claude calcula a média real pra você."*
- Um totalizador ao vivo ("Seu diário soma R$ X/mês") — o primeiro sustinho do chá
  já acontece aqui.

## Artefato 2 — Custos fixos e cartões

Duas seções na mesma página:

**Custos fixos:** linhas com nome + valor + dia do mês em que sai, já sugerindo os
clássicos (Aluguel/Financiamento, Condomínio, Luz, Água, Internet, Celular, Plano de
saúde, Academia, Assinaturas, Escola/Faculdade, Pensão, Parcelas), campo vazio =
fora. Botão **"+ adicionar custo fixo"**.

**Cartões de crédito:** começa perguntando *"até que mês você tem fatura pra
lançar?"* (seletor de mês/ano). Para cada cartão: nome (ex.: Nubank, Inter), **dia do
vencimento**, e um campo de valor de fatura **para cada mês** até o mês escolhido
(os meses são gerados de acordo com a escolha). Botões **"+ adicionar cartão"** e
**"+ adicionar mais meses"** — a pessoa adiciona quantos cartões e quantos meses
quiser. Dica: *"pra fatura que ainda não fechou, use o valor parcial do app do banco
ou repita a última — dá pra ajustar depois."*

Totalizador por mês no rodapé da seção (fixos + faturas daquele mês).

## O texto que cada artefato copia

Botão **"Copiar resultado"** fixo no rodapé (use `navigator.clipboard.writeText`
com fallback de `textarea` + `execCommand`, e mostre o texto num `<pre>` visível
caso a cópia falhe), com a instrução "cole na conversa com o Claude". Formato exato:

Artefato 1 copia:

```
### CHA REVELACAO DADOS v1
[gastos_diarios]
item;valor_mensal
Farmácia;200.00
Combustível;400.00
```

Artefato 2 copia:

```
### CHA REVELACAO DADOS v1
[custos_fixos]
nome;valor;dia_do_mes
Aluguel;1200.00;10
Internet;120.00;15

[cartoes]
cartao;vencimento_dia;mes;valor
Nubank;5;2026-09;2400.00
Nubank;5;2026-10;2300.00
Inter;12;2026-09;900.00
```

Valores com ponto decimal e sem "R$". Uma linha por cartão×mês. Detalhes que evitam
ambiguidade na construção:

- Os meses de fatura começam no **mês corrente** e vão até o mês que o aluno
  escolheu (o horizonte começa hoje).
- Normalize a digitação ao gerar o texto: aceite "1.200,00", "400,50" e "R$ 2150"
  nos campos e converta para ponto decimal.
- Dia ou vencimento deixado em branco: copie vazio mesmo (ex.: `Aluguel;1200.00;`)
  — ao receber a colagem, pergunte o dia que falta antes de seguir; nunca invente.
- Seções sem nenhum item ficam com o cabeçalho e nenhuma linha.

Ao receber cada colagem, confirme em uma frase o que entendeu ("anotei: 5 itens de
diário somando R$ 1.850/mês") antes de seguir — linha perdida no copia-e-cola é
comum.

## Como os dados viram preenchimento

- `[gastos_diarios]` → menu **Gastos diários** do app (nunca lançamentos).
- `[custos_fixos]` → lançamentos `Saida` no dia indicado, em cada mês do horizonte.
- `[cartoes]` → lançamentos `Cartao` no dia do vencimento de cada mês listado,
  descrição "Fatura <cartao>". Se o horizonte for além do último mês com fatura,
  repita o último valor conhecido nos meses restantes e avise o aluno de que esses
  são estimados.
