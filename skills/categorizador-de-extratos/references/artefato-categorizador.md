# Artefato categorizador

O aluno revisa a categorização num artefato interativo, não digitando no chat. O mesmo
desenho serve para duas variantes: **tipos** (Entrada/Saida/Diario/Economia/Cartao) e
**tags**. Construa um HTML de arquivo único, CSS e JS embutidos, sem `localStorage`
(não funciona em artefatos — guarde estado em variáveis JS).

## O que o artefato contém

1. **Cabeçalho**: mês/origem e um contador "X de Y revisados" (linhas com sugestão
   pré-marcada já contam como revisadas; o contador existe para os pendentes).
2. **Seção "Preciso da sua ajuda"** no topo, destacada: os lançamentos que você marcou
   como incertos. Quando você tiver uma melhor hipótese (ex.: Pix para pessoa física
   → Diário), deixe-a pré-marcada mesmo ali — destaque é para atrair o olho, não para
   esvaziar a seleção. Incerto sem hipótese nenhuma fica sem pré-marcação.
3. **Lista principal**: agrupe por estabelecimento/contraparte (uma linha por nome,
   mostrando quantas ocorrências e o valor somado — ex.: "iFood · 9x · R$ 412,30").
   Categorizar por estabelecimento reduz dezenas de decisões para poucas. Ocorrências
   do mesmo nome que precisem de categorias diferentes (raro) o aluno resolve
   escrevendo na descrição ou avisando no chat.
4. **Em cada linha**:
   - Variante tipos: 5 botões de seleção (Entrada · Saída · Diário · Economia ·
     Cartão), com a sua sugestão pré-marcada, e um campo de texto editável com a
     descrição limpa sugerida.
   - Variante tags: chips das tags existentes (multi-seleção — um lançamento pode ter
     mais de uma tag), sugestão pré-marcada, e um botão "+ nova tag" que abre um campo
     de texto.
5. **Botão "Copiar resultado"** fixo no rodapé: gera e copia o texto final, uma linha
   por estabelecimento:
   - tipos: `Estabelecimento = Tipo | Descrição` — no texto copiado, o Tipo sai na
     grafia do banco de dados (`Entrada`, `Saida`, `Diario`, `Economia`, `Cartao`,
     sem acento), para o parsing ser inequívoco; os acentos ficam só nos botões.
   - tags: `Estabelecimento = Tag1, Tag2`
   Use `navigator.clipboard.writeText` com fallback de `textarea` + `execCommand`, e
   mostre também o texto num `<pre>` visível caso a cópia automática falhe.
6. Instrução final visível: "cole o texto copiado de volta na conversa".

## Tom e capricho

Rótulos em português claro ("Entrada", "Saída", "Diário", "Economia", "Cartão" — na
interface pode acentuar; a grafia sem acento é só do banco de dados). Visual limpo,
botões grandes (o aluno pode estar no celular), cores suaves com o selecionado bem
evidente. Nada de jargão: "Diário = gastos do dia a dia" como dica de contexto no
topo ajuda quem está começando.

## Depois que o aluno colar o resultado

- Aplique as escolhas a todas as ocorrências de cada estabelecimento.
- Linha faltando ou mal formatada: pergunte só sobre ela, não reenvie o artefato
  inteiro.
- Se o aluno criou tag nova, crie na tabela `tag` antes de vincular (cor 1–6 à sua
  escolha, flags `conta_*` em `true`).
