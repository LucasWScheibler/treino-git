# ⌨️ Cola de comandos do Git

## Configuração (só uma vez por computador)

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
```

## O ciclo do dia a dia

```bash
git switch main                 # vai para a branch principal
git pull                        # traz as novidades do GitHub
git switch -c nome-da-branch    # cria uma branch nova e entra nela
# ... edita os arquivos ...
git status                      # o que mudou?
git diff                        # quais linhas mudaram?
git add arquivo.md              # prepara um arquivo (ou: git add . para todos)
git commit -m "Descreve a mudança"
git push -u origin nome-da-branch   # envia (o -u só na primeira vez)
gh pr create --fill             # abre a pull request
```

## Ver as coisas

```bash
git log --oneline               # histórico resumido
git branch                      # lista as branches (a atual tem *)
git switch outra-branch         # troca de branch
```

## Desfazer (sem pânico)

```bash
git restore arquivo.md          # descarta mudanças NÃO commitadas no arquivo
git restore --staged arquivo.md # tira o arquivo do "add" (mantém as mudanças)
git commit --amend -m "Nova mensagem"  # corrige a mensagem do último commit (antes do push)
```

## Conflito

1. O Git avisa `CONFLICT` depois de um `git pull` ou `git merge`.
2. Abra o arquivo, procure `<<<<<<<`, `=======` e `>>>>>>>`.
3. Deixe o texto do jeito certo e apague as três marcações.
4. Rode:
   ```bash
   git add arquivo.md
   git commit
   ```

## Boas mensagens de commit

- ✅ `Adiciona petit gâteau ao cardápio`
- ✅ `Corrige preço do suco de laranja`
- ❌ `mudanças`
- ❌ `asdfgh`
- ❌ `agora vai`
