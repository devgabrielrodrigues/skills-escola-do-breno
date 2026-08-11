# Tutorial do Rod — Skills da comunidade pro app do Breno

Duas skills pro Claude que preenchem o app do Breno por você e devolvem análise de verdade: o **Chá Revelação** 🌊 (projeta teus próximos meses e revela a cor do teu mar) e o **Categorizador de Extratos** 📊 (lança teu extrato categorizado e fecha com a análise do mês). Criadas pelo Rod, com autorização do dono do app, pra comunidade da Escola do Breno.

## O que você vai precisar

- Conta no **Claude** (claude.ai) com plano pago — skills e o modo Cowork não entram no plano gratuito.
- **App do Breno** (app.escoladobreno.com) com teu login funcionando.
- **Google Chrome** com a extensão **Claude in Chrome** conectada — é ela que deixa o Claude lançar no app pra você.
- Os dois arquivos que o Rod postou: `cha-revelacao.skill` e `categorizador-de-extratos.skill`.

## Como instalar as skills (2 minutos)

**Caminho 1 — pelo arquivo no chat:** se você recebeu o arquivo `.skill` numa conversa do Claude, clica no card do arquivo e toca em **Salvar skill**.

**Caminho 2 — pelas configurações:** em claude.ai, clica no teu perfil → **Configurações (Settings)** → procura a seção **Skills** (fica em Capacidades/Features) → ativa **"Run code & use tools"** se ele pedir → faz o **upload** do arquivo `.skill`.

Repete pro segundo arquivo e pronto. Os menus mudam de nome de vez em quando — se não achar, digita "skills" na busca das configurações.

## Skill 1 — Chá Revelação 🌊 (comece por ela)

**O que faz:** coloca no app tudo que já está contratado pra sair — faturas, custos fixos, gasto diário — junto com teu saldo de hoje, e deixa o app revelar o que vem pela frente. Verde ou vermelho, tu vai descobrir a cor do teu mar.

**Passo a passo:**

1. Abre uma tarefa do **Cowork** e diz: *"quero fazer meu chá revelação"*.
2. Responde o básico: **saldo em conta hoje**, se tem **salário fixo** (renda variável fica de fora de propósito — o parecer te diz quanto precisa entrar) e **quantos meses projetar** (padrão: 6).
3. O Claude te manda o **1º artefato — Gastos diários**: preenche quanto vai por mês com cada coisa (farmácia, combustível, comida, rolê…), toca em **Copiar resultado** e cola de volta na conversa.
4. Vem o **2º artefato — Custos fixos e cartões**: preenche os fixos com o dia que saem; nos cartões, escolhe **até que mês você tem fatura** e preenche o valor de cada mês. Dá pra adicionar mais cartões e mais meses. Copia e cola de volta.
5. O Claude mostra a **prévia** de tudo. Confere com calma e dá o *"pode lançar"*.
6. Deixa o **app do Breno aberto e logado no Chrome** — o Claude lança tudo em lote e preenche o menu **Gastos diários**.
7. Recebe o **parecer**: a cor do mar mês a mês, o número que importa, os gargalos e os próximos passos — no chat e num **HTML bonito** pra guardar (e postar na comunidade, se tiver coragem 👀).

**Sem Cowork agora?** A skill gera um bloco de texto — copia e cola numa tarefa do Cowork depois, que a skill reconhece e lança.

## Skill 2 — Categorizador de Extratos 📊 (todo mês)

**O que faz:** pega o extrato do teu banco (qualquer banco), categoriza cada lançamento, lança tudo no app e fecha com a análise de como foi o mês.

**Passo a passo:**

1. Baixa o **extrato do mês** no app do teu banco (PDF ou CSV).
2. Numa tarefa do **Cowork**, manda o arquivo e diz: *"quero lançar julho no app do breno"*.
3. O Claude **confere as somas** contra os totais que o próprio extrato declara — se não bater, ele para e investiga (de propósito: é a trava contra erro de leitura).
4. Ele te manda o **artefato categorizador**: o que ele não teve certeza aparece no topo pedindo tua ajuda; o resto já vem sugerido. Ajusta o que quiser, **Copiar resultado**, cola de volta.
5. **Prévia** → *"pode lançar"* → ele insere tudo em lote no app e confere no final.
6. Ele pergunta se você quer usar **tags** (etiquetas tipo "Mercado", "Carro", "Delivery"). Se quiser, vem outro artefato pra marcar — pode mais de uma tag por lançamento.
7. Fecha com a **análise do mês**: quanto entrou, quanto saiu, top 5 gastos e o que merece atenção — também em HTML.

## Como funciona por dentro (e a parte de segurança)

- O Claude lê teu extrato e **sempre confere as somas** contra os totais que o banco declara. Sem bater, nada é lançado.
- O lançamento acontece **na tua própria sessão logada** do app — por isso ele precisa estar aberto no Chrome. O Claude **nunca pede tua senha**.
- Ele **sempre mostra a prévia** e só lança depois do teu ok. E **nunca apaga nada** sem você pedir.
- Teus extratos ficam na **tua** conversa com o Claude — não passam pelo Rod, pelo Breno nem por ninguém da comunidade.

## Dicas rápidas

- **Fatura que ainda não fechou:** usa o valor parcial do app do banco ou repete a última — dá pra ajustar depois.
- **Mais de um banco?** Manda um extrato por vez que o Claude organiza.
- **Mar vermelho?** Respira. O parecer diz exatamente quanto falta, quando o buraco chega e onde mexer. Vermelho revelado é vermelho tratável — bem melhor que vermelho escondido.
- **Quer mudar alguma regra** (categorias, tom da análise, itens dos artefatos)? Pede pro Claude na hora, que ele ajusta — e **posta a ideia na comunidade** também, pra melhoria virar de todo mundo.

---

*Solução criada pelo Rod para a comunidade da Escola do Breno · 2026*
