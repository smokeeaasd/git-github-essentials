# 🌿 Conceitos de Branches e Colaboração

Antes de avançar no uso do Git, é importante entender como criar e gerenciar branches, compartilhar alterações e resolver possíveis conflitos. Esses conceitos garantem uma colaboração mais organizada e evitam problemas quando várias pessoas trabalham no mesmo projeto.

## 🌱 Branches

Uma **branch** é um caminho de desenvolvimento independente dentro do repositório. Com branches, você pode trabalhar em funcionalidades diferentes sem interferir no código principal.

- Criar uma branch:  

```bash
git branch nome-da-branch
```

- Alternar para uma branch existente:

```bash
git checkout nome-da-branch
```

Branches permitem que o desenvolvimento seja paralelo e seguro, mantendo a branch principal (`main`) estável.

## 🚀 Pull e Push

Quando várias pessoas trabalham no mesmo projeto, seu repositório local pode ficar desatualizado em relação ao remoto. Antes de começar a editar arquivos, é importante **trazer as alterações mais recentes do remoto** para o seu computador. Isso evita que você sobrescreva o trabalho de outros.  

- **Pull**: pega as mudanças novas do repositório remoto e atualiza seu repositório local.  
- **Push**: envia suas alterações do repositório local para o remoto.  

```bash
git pull origin main
git push origin minha-branch
```

Sempre faça um pull antes de começar a trabalhar, na branch correta, para evitar sobrescrever alterações feitas por outros.

## 🔄 Pull Request

Um **Pull Request (PR)** é a forma de propor alterações de uma branch para outra, normalmente de uma branch de desenvolvimento ou feature para `develop` ou `main`. Ele permite que outros membros da equipe **revisem e aprovem seu código** antes de integrá-lo, garantindo qualidade e evitando erros na base principal.

### Por que usar Pull Requests?

- 👀 Revisão de código: outros desenvolvedores podem conferir sua implementação.  
- ✅ Garantia de qualidade: ajuda a identificar bugs ou inconsistências antes do merge.  
- 🔄 Histórico claro: todas as alterações ficam documentadas no repositório remoto.  
- 🤝 Colaboração: facilita o trabalho em equipe e mantém o fluxo organizado.

### Como funciona na prática

**1.** Crie uma branch para sua funcionalidade ou correção:  

```bash
git checkout -b minha-feature
```

**2.** Faça commits das alterações nessa branch:

```bash
git add .
git commit -m "Implementa nova funcionalidade"
```

**3.** Envie sua branch para o repositório remoto:

```bash
git push origin minha-feature
```

**4.** No GitHub, abra um Pull Request da sua branch para a branch de destino (`develop` ou `main`).

**5.** Após revisão e aprovação, o Pull Request é **mesclado** na branch de destino, integrando suas alterações de forma segura.

Usar Pull Requests ajuda a manter o código organizado e reduz riscos de conflitos ou bugs na base principal.