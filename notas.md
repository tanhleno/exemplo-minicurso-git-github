# Minicurso Git/GitHub

## O que é Git?

Um programa que fornece ferramentas para
versionamento de código.

## O que é GitHub?

Uma plataforma que oferta o serviço de
hospedagem de repositórios remotos.

## Versionamento com Git

### Como iniciar um repositório?

#### Pelo terminal

  - Dirigir-se ao diretório do projeto
  - Executar `git init`

#### Pelo VS Code

  - Vá em _Source Control_
  - Clique em _Initialize Repository_

### Como salvar no versionamento

#### Staged area

O que é? Como adicionar.

#### Commit

Primeiro configurar nome de usuário e email.

```
git config user.name "<seu nome>"
git config user.email "<seu email>"
```

### Duas formas de reverter um commit

`git revert <codigo do commit>`
Obs. Você pode usar `HEAD` para se referir ao último commit.

`Undo Last Commit`
Apaga o ultimo commit do repositório.

### Branchs

Ramificações são importantes para trabalhar em equipe.

### Merge

Serve para unir alterações em diferentes ramificações.
