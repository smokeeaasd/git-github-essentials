# 🏷️ Tags e Versionamento

Em projetos de software, é comum precisar **marcar versões específicas do código**, como lançamentos ou marcos importantes. O Git permite fazer isso usando **tags**, que funcionam como marcadores fixos no histórico.

## Por que usar tags?

* 📌 Identificar versões estáveis do projeto.
* 🕰️ Facilitar o rollback para versões anteriores caso algo dê errado.
* 🗂️ Organizar releases e milestones importantes, ajudando a equipe a localizar commits específicos rapidamente.

## Tipos de tags

* **Lightweight (leve)**: apenas um marcador do commit, sem informações extras.
* **Annotated (anotada)**: inclui autor, data, mensagem e é armazenada como um objeto completo no Git.

Exemplos práticos:

```bash
# Tag leve
git tag v1.0

# Tag anotada
git tag -a v1.0 -m "Primeira versão estável do projeto"
```

## Visualizando e compartilhando tags

* Listar todas as tags no repositório:

```bash
git tag
```

* Enviar tags para o repositório remoto:

```bash
git push origin v1.0
# ou todas as tags de uma vez
git push origin --tags
```

## Boas práticas de versionamento

* Use tags para **lançamentos ou versões importantes**.

* Prefira o padrão **SemVer (Semantic Versioning)**: `major.minor.patch`

  * `v2.0.0` → **major**: grande atualização que pode quebrar compatibilidade ou mudar funcionalidades importantes
  * `v2.1.0` → **minor**: adiciona funcionalidades sem quebrar compatibilidade
  * `v2.1.1` → **patch**: correção de bugs ou ajustes pequenos

Evite alterar uma tag que já foi publicada no remoto, para não confundir a equipe ou quebrar histórico.