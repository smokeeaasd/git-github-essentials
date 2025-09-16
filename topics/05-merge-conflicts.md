# ⚠️ Merge Conflicts

Quando várias pessoas trabalham no mesmo projeto, às vezes duas alterações entram em conflito. Um **merge conflict** acontece quando o Git não consegue combinar automaticamente mudanças feitas na mesma linha ou em arquivos que não podem ser reconciliados.  

Entender e resolver conflitos é essencial para manter o código limpo e evitar perda de alterações.

## 🔍 Como identificar um conflito

Após um `git pull` ou `git merge`, o Git avisará se houver conflitos:  

```bash
Auto-merging arquivo.txt
CONFLICT (content): Merge conflict in arquivo.txt
````

Você também pode usar `git status` para ver quais arquivos precisam de atenção:

```bash
git status
# mostra "both modified" nos arquivos com conflito
```

## ✏️ Resolvendo conflitos

**1.** Abra o arquivo com conflito. O Git marcará as alterações conflitantes assim:

```
<<<<<<< HEAD
versão da sua branch
=======
versão da branch que você está mesclando
>>>>>>> nome-da-branch
```

**2.** Edite o arquivo manualmente, escolhendo quais alterações manter ou combinando as duas versões.
**3.** Após resolver, adicione o arquivo à staging:

```bash
git add arquivo.txt
```

**4.** Faça o commit para finalizar o merge:

```bash
git commit -m "Resolvido merge conflict em arquivo.txt"
```

## 💡 Dicas para evitar conflitos

* Faça `git pull` antes de começar a trabalhar, para ter sempre a versão mais atual do projeto.
* Mantenha suas alterações pequenas e frequentes.
* Comunique-se com a equipe sobre arquivos que estão sendo modificados simultaneamente.
* Use Pull Requests para revisão de código antes de integrar mudanças na branch principal.

Aprender a lidar com merge conflicts é um passo importante para trabalhar em equipe de forma organizada e manter o fluxo do GitFlow funcionando sem surpresas. 🚀