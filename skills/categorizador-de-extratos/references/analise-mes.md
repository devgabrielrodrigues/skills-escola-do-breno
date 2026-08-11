# Análise do mês (fechamento em HTML)

Depois que o mês está lançado e verificado no app, feche o ciclo com a análise de
como foi o mês — no chat, em poucas linhas, e num artefato HTML caprichado que o
aluno guarda e compartilha. Não espere pedido: lançar sem ler os números é perder a
melhor parte.

## Conteúdo

1. **Resumo do mês** em três números grandes: quanto entrou, quanto saiu (Saida +
   Diario + Cartao), quanto sobrou (ou faltou). Se sobrou, diga quanto disso virou
   `Economia`; se faltou, de onde saiu a diferença (saldo anterior).
2. **Onde foi o dinheiro**: barras horizontais em CSS por tipo, e o **top 5 de
   estabelecimentos/destinos** do mês com valor e número de ocorrências ("iFood ·
   9x · R$ 412") — é aqui que o aluno se reconhece.
3. **Destaques**: 2 ou 3 observações que os números sustentam — o gasto pequeno que
   repetiu muito e somou grande, o fixo que subiu, o quanto a fatura do cartão
   representa da renda. Se houver mês anterior lançado no app, compare ("diário
   subiu R$ 300 vs. julho").
4. **Uma sugestão prática** com número, no espírito de melhoria — nunca sermão.

## Forma

- Arquivo único, CSS embutido, sem bibliotecas externas, sem `localStorage`, bonito
  no celular.
- Tom leve e direto, o mesmo da conversa; zero economês.
- Rodapé: *"Categorizador de Extratos — solução criada pelo Rod para a comunidade
  da Escola do Breno"*.
- Os números do HTML vêm da verificação final (o GET pós-lançamento) — a mesma
  fonte do que você relatou no chat, para nunca divergirem.
