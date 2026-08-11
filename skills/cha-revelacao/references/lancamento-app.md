# Lançamento no app do Breno (modo Cowork)

O app (https://app.escoladobreno.com/saldos) usa Supabase como backend. O formulário
da interface é manual — um mês tem dezenas de lançamentos, então inserir pela UI é
inviável. O método validado é inserir via REST usando a própria sessão do aluno.

## Estrutura dos dados

Tabela `movimentacao`:

| Campo | Formato |
|---|---|
| `valor` | número **positivo** (o tipo dá a direção) |
| `data` | `YYYY-MM-DD` |
| `descricao` | texto curto e limpo |
| `tipo` | exatamente um de: `Entrada`, `Saida`, `Diario`, `Economia`, `Cartao` |
| `user_id` | UUID do aluno |

Tags (opcionais): tabela `tag` (campos `nome`, `cor` 1–6, `user_id`, flags `conta_*`
— crie novas tags com todas as flags `conta_*` em `true`) e tabela de vínculo
`movimentacao_tag` (`movimentacao_id` + `tag_id`). Um lançamento pode ter várias tags.

Restrições que importam:
- `Economia` não aceita negativo → quando um investimento tem aplicação e resgate no
  mesmo mês, lance só o líquido.
- Não existe "editar em lote" seguro: prevenir (prévia + teste) é muito mais barato
  que corrigir.

## Capturar as credenciais da sessão

Nunca peça a senha do aluno. O que você precisa está na sessão já logada dele:

1. Peça para o aluno **abrir o app e fazer login** no Chrome.
2. Com o Claude in Chrome, navegue até `https://app.escoladobreno.com/saldos` (ou peça
   ao aluno para abrir) e use a leitura de requisições de rede
   (`read_network_requests`) filtrando por `supabase`.
3. De qualquer requisição a `*.supabase.co/rest/v1/...`, anote:
   - a **URL base** (ex.: `https://xxxx.supabase.co`),
   - o header **`apikey`** (chave pública do projeto),
   - o header **`Authorization: Bearer <token>`** (o token da sessão do aluno),
   - o **`user_id`**: aparece nos filtros das próprias queries (`user_id=eq.<uuid>`);
     se não aparecer, decodifique o payload do JWT (campo `sub`) — o token é um JWT
     padrão, o meio dele em base64.
4. Se recarregar a página não gerar requisições, interaja com o app (troque de mês,
   abra a lista de movimentações) para forçar chamadas.

Sem Claude in Chrome disponível, a alternativa é o aluno copiar uma requisição do
DevTools (aba Network → botão direito → Copy as cURL) e colar — extraia os mesmos
campos. Só ofereça esse caminho se o aluno se sentir confortável.

**Segurança:** esse token dá acesso total à conta do aluno no app. Use-o somente
nesta sessão, nunca o grave em arquivo, memória ou artefato, e nunca o mostre de
volta no chat (refira-se a ele como "o token").

## Sequência de lançamento

1. **Re-conferir o bloco**: some as linhas e compare com `total_entradas` /
   `total_saidas` do cabeçalho. Copia-e-cola perde linha com facilidade; se não
   bater, mostre a diferença e peça o bloco de novo.
2. **Prévia completa**: mostre a tabela (data, tipo, valor, descrição) e os totais.
   Só continue com o "pode lançar" explícito do aluno.
3. **Teste com 1**: insira um único lançamento e confira — via GET ou pedindo ao
   aluno para olhar a tela do app. Isso valida token, permissão e formato.

   ```
   POST {base}/rest/v1/movimentacao
   Headers: apikey, Authorization: Bearer <token>,
            Content-Type: application/json, Prefer: return=representation
   Body: {"valor": 35.90, "data": "2026-07-02", "descricao": "iFood",
          "tipo": "Diario", "user_id": "<uuid>"}
   ```

4. **Lote**: o mesmo POST aceita um array JSON com todos os lançamentos restantes.
   Em lotes muito grandes (200+), quebre em partes de ~100.
5. **Verificação final**: GET com filtro do período e confira a contagem e as somas
   por tipo contra o bloco:

   ```
   GET {base}/rest/v1/movimentacao?user_id=eq.<uuid>&data=gte.2026-07-01&data=lte.2026-07-31&select=tipo,valor
   ```

6. **Relate** ao aluno: quantos lançamentos, totais por tipo, e qualquer coisa que
   mereça atenção.

## Se algo der errado

- Erro no meio do lote: pare, faça um GET para listar o que entrou, mostre ao aluno
  e pergunte como seguir (completar o restante costuma ser melhor que recomeçar).
- 401/403: o token expirou — recapture da sessão (peça ao aluno para recarregar a
  página logado).
- Nunca use DELETE ou PATCH sem pedido explícito do aluno, caso a caso.

## Menu "Gastos diários"

Além das movimentações, o app tem o menu **Gastos diários**: cada item de gasto
variável (farmácia, combustível, comida, bares…) recebe um **valor mensal**, e o
próprio app calcula e projeta esses gastos no horizonte — não lance esses valores
como movimentações `Diario`.

A tabela por trás dessa seção é descoberta em runtime, igual às credenciais: com a
seção aberta no navegador, leia as requisições a `*.supabase.co/rest/v1/...` e
replique o formato que aparecer (mesmos headers). Teste com **1 item**, confira na
tela do app, e só então insira o restante. Se o formato não ficar claro, preencha
pelo formulário da própria seção via navegador — são poucos itens, é rápido. Se o
aluno já tiver itens cadastrados ali, mostre antes e pergunte o que atualizar em vez
de duplicar.

## Formato do bloco de lançamentos (para colar no Cowork)

Quando o preenchimento for preparado numa conversa sem acesso ao app, entregue os
lançamentos neste formato exato — é ele que a skill reconhece ao ser colado numa
tarefa do Cowork:

```
### LANÇAMENTOS APP BRENO v1
mes: 2026-09 a 2027-02
origem: chá revelação
total_entradas: 6000.00
total_saidas: 21540.00
---
data;tipo;valor;descricao
2026-09-01;Entrada;6000.00;Saldo Inicial
2026-09-05;Cartao;2400.00;Fatura Nubank
2026-09-10;Saida;1200.00;Aluguel
---
gastos_diarios;valor_mensal
Farmácia;200.00
Combustível;400.00
Comida;900.00
```

`total_entradas` soma as linhas `Entrada`; `total_saidas` soma todo o resto (as
linhas de `gastos_diarios` ficam fora dos totais). A seção `gastos_diarios` é
opcional e **não vira movimentação**: quem recebe o bloco no Cowork usa essas linhas
para preencher o menu "Gastos diários" do app. Ao receber um bloco colado, re-some
as linhas e confira contra o cabeçalho antes de lançar — copia-e-cola perde linha
com facilidade.
