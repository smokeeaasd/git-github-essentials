# 🗃 Conceitos Básicos de Git

Depois de instalar o Git, é hora de começar a trabalhar com seu **primeiro repositório**. Entender os conceitos básicos ajuda a organizar o código e a colaborar com outras pessoas de forma segura.

## 🏠 Repositório Local e Remoto

Um **repositório local** é o espaço no seu computador onde o Git guarda todo o histórico do projeto. É aqui que você cria arquivos, faz alterações e salva seu progresso.  

Um **repositório remoto** é a versão do projeto armazenada em servidores como GitHub, GitLab ou Bitbucket. Ele permite compartilhar o código com outros desenvolvedores e manter uma cópia segura na nuvem.  

- Criar um repositório local:  

```bash
git init
```

- Clonar um repositório remoto:

```bash
git clone <url-do-repositorio>
```

## ⚙️ Configurando o Usuário

Antes de salvar alterações, é importante configurar seu nome e e-mail. Essa configuração pode ser global, válida para todos os repositórios, ou local, válida apenas para o repositório atual:

- Configuração global:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"
```

- Configuração local:

```bash
git config user.name "Seu Nome"
git config user.email "seu.email@exemplo.com"
```

## 💾 Salvando Alterações com Commit

O commit registra as alterações feitas no repositório local. Cada commit deve ser uma unidade de trabalho clara, como adicionar uma função ou corrigir um bug pequeno.

```bash
git add <arquivo>       # Adiciona arquivos à área de preparação
git restore <arquivo>   # Remove arquivos da área de preparação
git commit -m "Mensagem clara sobre a alteração"
```

## 🔗 Entendendo o `origin` e o `git branch`

Quando você clona um repositório remoto, o Git cria automaticamente um apelido chamado `origin`.
Esse nome é apenas uma referência padrão para o repositório remoto de onde o projeto foi clonado.
Você pode visualizar os repositórios remotos configurados com:

```bash
git remote -v
```

Se você criou o repositório localmente com `git init` e depois criou um repositório no GitHub, será necessário conectar os dois manualmente:

```bash
git remote add origin <url-do-repositorio>
```

## 🚀 Enviando Alterações para o Remoto

Depois de fazer commits, você pode enviar suas alterações para o repositório remoto com o push, garantindo que outros desenvolvedores tenham acesso ao seu trabalho:

```bash
git push origin main
```

Esse fluxo básico de init → add → commit → push permite começar a trabalhar de forma organizada com Git, mesmo em projetos simples.
