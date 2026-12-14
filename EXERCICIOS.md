# 🏋️ Exercícios

Faça na ordem. Cada exercício usa o que você aprendeu no anterior.
Se algo der errado, **não tem problema**: é um repositório de treino. Na pior das hipóteses, apague e comece de novo.

> 💡 O GitHub muda o visual de vez em quando. Se um botão não estiver exatamente onde eu disse, procure um nome parecido.

---

## Exercício 1: Criar o repositório e subir os arquivos

**Objetivo:** ter este projeto na sua conta do GitHub.

1. Crie uma conta gratuita em [github.com](https://github.com), se ainda não tiver.
2. No canto superior direito, clique no **+** e depois em **New repository**.
3. Em *Repository name*, escreva `treino-git`.
4. Deixe como **Public** (ou Private, tanto faz) e **não marque** nenhuma opção de "Add a README". Clique em **Create repository**.
5. Na página que aparecer, clique no link **uploading an existing file**.
6. Descompacte o arquivo `.zip` que você recebeu e arraste **todos os arquivos** (não a pasta, os arquivos de dentro dela) para a página.
7. Lá embaixo, em *Commit changes*, escreva a mensagem `Primeira versão do projeto` e clique em **Commit changes**.

✅ **Deu certo se:** você vê os arquivos listados e o README aparece formatado embaixo deles.

🧠 **O que você aprendeu:** você acabou de fazer seu **primeiro commit**. Clique em "commits" (perto do topo, com um ícone de relógio) para ver o histórico.

---

## Exercício 2: Um commit direto na main

**Objetivo:** entender o que é um commit e ver o histórico.

1. Clique no arquivo `cardapio.md`.
2. Clique no ícone de **lápis** ✏️ (Edit this file).
3. Em *Bebidas*, adicione uma linha: `- Refrigerante: R$ 7,00`
4. Clique em **Commit changes...**.
5. Na janela, escreva a mensagem: `Adiciona refrigerante ao cardápio`.
6. Deixe marcada a opção **Commit directly to the main branch** e confirme.
7. Agora clique em **History** (no topo do arquivo) e clique no seu commit.

✅ **Deu certo se:** você vê a linha nova em **verde** (isso é o *diff*).

🧠 **O que você aprendeu:** cada commit é uma "foto" com legenda. Mensagens boas começam com um verbo e dizem o que mudou.

⚠️ **Por que não fazer sempre assim?** Em projetos reais, ninguém mexe direto na `main`. Você trabalha numa branch e pede revisão por PR. É o próximo exercício.

---

## Exercício 3: Branch, pull request e merge (o mais importante!)

**Objetivo:** fazer exatamente o que seu amigo fez na Pumpkin.

### Parte A: criar uma branch

1. Na página inicial do repositório, clique no botão que diz **main** (com um ícone de galho, à esquerda, acima dos arquivos).
2. Digite `adiciona-sobremesa` e clique em **Create branch adiciona-sobremesa from main**.
3. Repare que o botão agora diz `adiciona-sobremesa`. Você está trabalhando na cópia paralela.

### Parte B: fazer a mudança

4. Abra o `cardapio.md`, clique no lápis ✏️.
5. Em *Sobremesas*, adicione: `- Petit gâteau: R$ 26,00`
6. Clique em **Commit changes...**, escreva `Adiciona petit gâteau` e confirme (o commit vai para a branch `adiciona-sobremesa`, não para a main).

### Parte C: abrir o pull request

7. Volte à página inicial do repositório. Deve aparecer uma faixa amarela: **adiciona-sobremesa had recent pushes**. Clique em **Compare & pull request**.
   - Se a faixa não aparecer: clique na aba **Pull requests** → **New pull request** → em *compare*, escolha `adiciona-sobremesa`.
8. Confira no topo: `base: main` ← `compare: adiciona-sobremesa`. Isso quer dizer "quero levar as mudanças da minha branch para a main".
9. Escreva um título (`Adiciona petit gâteau às sobremesas`) e uma descrição curta, por exemplo:
   ```
   Clientes pediram uma sobremesa de chocolate.
   Adicionei o petit gâteau por R$ 26,00.
   ```
10. Clique em **Create pull request**.
11. Explore a aba **Files changed**: é ali que os revisores olham o seu código.

### Parte D: fazer o merge

12. Na aba **Conversation**, clique em **Merge pull request** → **Confirm merge**.
13. O GitHub vai oferecer **Delete branch**. Pode apagar: o trabalho já está na main.
14. Volte ao `cardapio.md` na `main` e confira o petit gâteau lá.

✅ **Deu certo se:** a PR aparece com a etiqueta roxa **Merged**.

🧠 **O que você aprendeu:** agora você pode dizer "uma PR minha foi mergeada". No mundo real, quem faz o merge é o mantenedor do projeto, depois de revisar.

---

## Exercício 4: Revisão de código (pedir e fazer ajustes)

**Objetivo:** ver o vai-e-volta de uma revisão, que é como as PRs funcionam de verdade.

1. Crie uma branch chamada `nova-bebida` (como no exercício 3).
2. Nela, adicione em *Bebidas*: `- Cafe expresso: R$ 5,00` (sem acento de propósito).
3. Abra a PR, mas **não faça o merge ainda**.
4. Agora finja ser o revisor: na aba **Files changed**, passe o mouse sobre a linha nova e clique no **+** azul que aparece à esquerda. Escreva: `Faltou o acento: "Café"`. Clique em **Start a review** (ou **Add single comment**).
   - Se você usou "Start a review", clique em **Finish your review** (ou **Review changes**) e em **Submit review**.
5. Agora volte a ser o autor: abra o `cardapio.md` **na branch `nova-bebida`**, corrija para `Café`, e faça o commit **na mesma branch**.
6. Volte à PR e veja: o novo commit apareceu sozinho na PR!
7. Na conversa, clique em **Resolve conversation** no comentário, e então faça o merge.

✅ **Deu certo se:** a PR tem 2 commits e foi mergeada.

🧠 **O que você aprendeu:** uma PR não é "enviar e pronto". Você continua fazendo commits na mesma branch até o revisor ficar satisfeito. Isso é normal e acontece até com programadores experientes.

---

## Exercício 5: Conflito de merge

**Objetivo:** perder o medo de conflitos. Aqui você vai **provocar** um de propósito.

O cenário: dois garçons mudaram o prato do dia ao mesmo tempo.

1. Crie a branch `prato-do-dia-lasanha` a partir da `main`. Nela, mude a última linha do `cardapio.md` para:
   `Prato do dia: Lasanha à bolonhesa`
   Faça o commit.
2. Volte para a `main` (botão do galho → `main`). Crie **outra** branch a partir da main: `prato-do-dia-ravioli`. Nela, mude a **mesma linha** para:
   `Prato do dia: Ravioli de queijo`
   Faça o commit.
3. Abra uma PR para **cada uma** das duas branches (não faça merge ainda).
4. Faça o merge da PR da **lasanha**. Tudo certo.
5. Abra a PR do **ravioli**. Agora aparece: **This branch has conflicts that must be resolved**. 🎉 Você criou seu primeiro conflito!
6. Clique em **Resolve conflicts**. Você vai ver algo assim:
   ```
   <<<<<<< prato-do-dia-ravioli
   Prato do dia: Ravioli de queijo
   =======
   Prato do dia: Lasanha à bolonhesa
   >>>>>>> main
   ```
   Isso quer dizer: "entre `<<<<<<<` e `=======` está a versão da sua branch; entre `=======` e `>>>>>>>` está a versão que já está na main. Escolha."
7. Apague as linhas com `<<<<<<<`, `=======` e `>>>>>>>` e deixe o texto final do jeito que você decidir. Por exemplo:
   `Prato do dia: Ravioli de queijo (segunda) e Lasanha à bolonhesa (terça)`
8. Clique em **Mark as resolved** e depois em **Commit merge**.
9. Agora faça o merge da PR.

✅ **Deu certo se:** a última linha do cardápio na `main` é a que você escolheu, sem os símbolos `<<<`, `===` ou `>>>`.

🧠 **O que você aprendeu:** um conflito não é um erro. É o Git dizendo "duas pessoas mexeram aqui, um humano precisa decidir". Resolver = editar o texto até ficar do jeito certo e apagar as marcações.

---

## Exercício 6: Issue fechada por uma PR

**Objetivo:** ligar uma tarefa (issue) a uma solução (PR), como em projetos open source.

1. Vá na aba **Issues** → **New issue**.
2. Título: `Falta o nome de quem está aprendendo na equipe`. Descrição: `O arquivo equipe.md não tem o meu nome.` Clique em **Create**. Repare no número dela (provavelmente `#1` ou próximo).
3. Crie a branch `adiciona-meu-nome`, edite o `equipe.md` e adicione uma linha na tabela com seu nome e a função `Aprendiz de Git`.
4. Abra a PR. Na descrição, escreva `Closes #1` (troque `1` pelo número da sua issue).
5. Faça o merge e volte na aba **Issues**.

✅ **Deu certo se:** a issue foi **fechada sozinha** quando a PR foi mergeada.

🧠 **O que você aprendeu:** em projetos como a Pumpkin, quase toda PR resolve uma issue. Palavras como `Closes`, `Fixes` ou `Resolves` seguidas de `#número` fecham a issue automaticamente.

Aproveite e marque os exercícios 1 a 6 como feitos no `README.md` (troque `[ ]` por `[x]`), usando uma branch e uma PR, claro. 😉

---

## Exercício 7: Git no seu computador

**Objetivo:** fazer tudo o que você já fez, mas pelo terminal. É assim que programadores trabalham no dia a dia.

1. **Instale o Git:**
   - Windows: baixe em [git-scm.com](https://git-scm.com) e instale com as opções padrão. Depois use o programa **Git Bash**.
   - Mac: abra o Terminal e digite `git --version`. Se não estiver instalado, o Mac vai oferecer instalar.
   - Linux: `sudo apt install git` (Ubuntu/Debian).
2. **Diga ao Git quem você é** (só uma vez):
   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu-email-do-github@exemplo.com"
   ```
3. **Instale o GitHub CLI** em [cli.github.com](https://cli.github.com) e faça login. Isso evita dor de cabeça com senha:
   ```bash
   gh auth login
   ```
   Escolha GitHub.com → HTTPS → Login with a web browser, e siga as instruções.
4. **Clone o repositório** (troque `SEU-USUARIO`):
   ```bash
   git clone https://github.com/SEU-USUARIO/treino-git.git
   cd treino-git
   ```
5. **Crie uma branch, mude algo, faça commit e envie:**
   ```bash
   git switch -c adiciona-entrada
   ```
   Abra o `cardapio.md` num editor de texto (Bloco de Notas, VS Code...) e adicione em *Entradas*: `- Carpaccio: R$ 32,00`. Salve. Depois:
   ```bash
   git status                      # mostra o que mudou
   git diff                        # mostra exatamente as linhas
   git add cardapio.md             # prepara o arquivo para o commit
   git commit -m "Adiciona carpaccio às entradas"
   git push -u origin adiciona-entrada
   ```
6. **Abra a PR** pelo site (vai aparecer a faixa amarela) ou pelo terminal:
   ```bash
   gh pr create --fill
   ```
7. Faça o merge pelo site. Depois, **atualize seu computador**:
   ```bash
   git switch main
   git pull
   ```

✅ **Deu certo se:** depois do `git pull`, o carpaccio aparece no `cardapio.md` do seu computador, na `main`.

🧠 **Desafio extra:** repita o exercício 5 (conflito) pelo terminal. Quando der conflito, abra o arquivo no editor, resolva as marcações e rode `git add` e `git commit`.

---

## Exercício 8: Contribuir com um projeto de verdade

**Objetivo:** fazer uma PR num projeto que **não é seu**, igual ao seu amigo.

A diferença para tudo que você fez até aqui: você não tem permissão para criar branches no projeto dos outros. Então primeiro você faz um **fork** (uma cópia na sua conta), trabalha nele e abre a PR do seu fork para o projeto original.

1. Comece pelo projeto **First Contributions**, feito exatamente para isso: [github.com/firstcontributions/first-contributions](https://github.com/firstcontributions/first-contributions). Ele tem tutorial em português e aceita a sua PR de verdade.
2. Clique em **Fork** no topo da página e siga o README deles.
3. Depois disso, procure projetos com issues marcadas como **good first issue**: são tarefas que os mantenedores separaram para iniciantes.

✅ **Deu certo se:** alguém de fora mergeou a sua PR. Parabéns, você contribuiu com open source! 🎉
