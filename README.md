# 🌊 Skills da Comunidade — App do Breno

Duas skills pro **Claude** que preenchem o [app do Breno](https://app.escoladobreno.com)
por você e devolvem análise financeira de verdade. Criadas pelo **Rod** para a
comunidade da **Escola do Breno**, com autorização do dono do app.
Link para assinatura da escola do Breno. 
https://indique.planilhadobreno.com.br/bem-vindo/5u4h8x2gqn

| Skill | O que faz | Quando usar |
|---|---|---|
| 🌊 **Chá Revelação** | Coloca no app tudo que já está contratado pra sair — faturas, custos fixos, gasto diário — junto com o saldo de hoje, e revela a cor do seu mar: **verde** ou **vermelho**. Fecha com um parecer completo em texto e HTML. | Uma vez, pra começar (e sempre que quiser refazer a projeção) |
| 📊 **Categorizador de Extratos** | Lê o extrato do seu banco (qualquer banco), categoriza cada lançamento, lança tudo no app em lote e fecha com a análise do mês. | Todo mês |

## ⬇️ Instalação rápida

1. Baixe os dois arquivos da pasta [`downloads/`](downloads/):
   [`cha-revelacao.skill`](downloads/cha-revelacao.skill) e
   [`categorizador-de-extratos.skill`](downloads/categorizador-de-extratos.skill)
   *(na página do arquivo, clique em **Download raw file**)*.
2. Em [claude.ai](https://claude.ai): perfil → **Configurações (Settings)** →
   seção **Skills** (fica em Capacidades/Features) → ative **"Run code & use tools"**
   se pedir → **upload** de cada arquivo `.skill`.
3. Pronto. É só abrir uma tarefa do Cowork e dizer *"quero fazer meu chá revelação"*.

O passo a passo completo, com o fluxo das duas skills, está no
[**Tutorial do Rod**](tutorial/tutorial-do-rod.md) ([versão PDF](tutorial/tutorial-do-rod.pdf)).

## ✅ O que você precisa

- Conta no **Claude** com plano pago (skills e o modo Cowork não entram no gratuito);
- **App do Breno** com seu login funcionando;
- **Google Chrome** com a extensão **Claude in Chrome** conectada — é ela que permite
  ao Claude lançar as movimentações no app pra você.

## 🔒 Segurança

- Tudo roda **na sua conta e na sua sessão logada** do app — seus extratos ficam na
  sua conversa com o Claude e não passam por ninguém (nem pelo Rod, nem pelo Breno).
- O Claude **nunca pede sua senha**. Ele usa a sessão que você já abriu no Chrome.
- Toda escrita no app passa por **prévia + sua aprovação**, começa com 1 lançamento
  de teste e termina com conferência das somas. Nada é apagado sem você pedir.

## 📁 O que tem neste repositório

```
downloads/   → os arquivos .skill prontos pra instalar
skills/      → o código-fonte das skills (SKILL.md + referências), documentado
tutorial/    → o Tutorial do Rod em Markdown e PDF
exemplos/    → os artefatos que as skills geram, com dados fictícios
               (categorizador, tags, coleta de gastos diários, fixos e cartões)
```

Os exemplos abrem direto no navegador — bom pra ver como é antes de usar.

## 💡 Sugestões e melhorias

Achou um caso que a skill não cobre? Quer uma categoria, uma regra ou um tom
diferente na análise? Poste sua sugestão **na comunidade da Escola do Breno** — é lá
que as melhorias são discutidas e viram versão nova. Issues aqui no GitHub também
são bem-vindas.

## ⚠️ Aviso

Projeto da comunidade, sem vínculo oficial com o app. As análises geradas são
educacionais — não são recomendação de investimento. Revise sempre a prévia antes de
autorizar qualquer lançamento.

---

*Solução criada pelo **Rod** para a comunidade da **Escola do Breno** · 2026*
