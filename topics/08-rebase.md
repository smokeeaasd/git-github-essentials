# 🔄 Rebase

O **rebase** é uma forma de aplicar os commits de uma branch em outro ponto da árvore de commits. Diferente do merge, que cria um commit de união, o rebase "reaplica" as alterações, mantendo o histórico mais **linear e limpo**.

## Por que usar Rebase?

* Limpar o histórico de commits, evitando merges complexos.
* Atualizar sua branch com alterações da branch principal (`main` ou `develop`) antes de integrá-la.
* Facilitar a leitura do histórico, mostrando uma sequência contínua de commits.

## Como funciona na prática

1. Suponha que você está em uma branch de feature:

```bash
git checkout minha-feature
```

2. Rebase para atualizar com a branch principal:

```bash
git rebase develop
```

Isso aplica os commits da sua branch como se tivessem sido feitos **após os commits mais recentes de `develop`**.

## ⚠️ Cuidados

* Nunca faça rebase em branches que já foram enviadas para o remoto e usadas por outros, pois isso **reescreve o histórico** e pode causar conflitos.
* Se ocorrerem conflitos durante o rebase, o Git pausará o processo e permitirá que você resolva manualmente:

```bash
# resolver o conflito nos arquivos
git add arquivo.txt
git rebase --continue
```

## 💡 Dicas

* Use rebase para manter sua branch atualizada antes de criar um Pull Request.
* Prefira merge quando quiser preservar o histórico completo das integrações.
* Combine rebase e merge de forma consciente para manter o repositório organizado e seguro.

Rebase é uma ferramenta poderosa para manter o histórico de commits limpo e facilitar a colaboração em equipe, mas exige cuidado para não sobrescrever alterações de outros desenvolvedores. 🚀