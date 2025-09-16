# 📝 Estratégias de Commits e Mensagens Claras

Manter commits claros e frequentes é essencial para que o histórico do projeto seja **organizado, legível e fácil de auditar**. Além disso, boas mensagens ajudam a equipe a entender rapidamente o que foi alterado.

## 📌 Commits Frequentes

* Faça commits **pequenos e atômicos**, cada um focado em uma mudança ou funcionalidade.
* Evite acumular muitas alterações em um único commit.
* Commits frequentes facilitam **revisões de código, revert de alterações e resolução de conflitos**.

Exemplo prático:

```bash
# ❌ Ruim: muitos arquivos e mudanças diferentes
git commit -m "Alterações gerais no projeto" # Mensagem genérica

# ✅ Bom: mudanças claras e separadas
git commit -m "fix(login): corrigir bug de validação de email"
git commit -m "feat(profile): adicionar campo de telefone no cadastro"
```

## 📖 Conventional Commits

O padrão **Conventional Commits** ajuda a padronizar mensagens de commit, facilitando leitura e automação (ex.: geração de changelogs).

Formato básico:

```
<tipo>(escopo opcional): descrição curta
```

### Tipos comuns:

* `feat`: nova funcionalidade
* `fix`: correção de bug
* `docs`: documentação
* `style`: ajustes de formatação ou estilo
* `refactor`: refatoração de código
* `test`: inclusão ou alteração de testes
* `chore`: tarefas de manutenção, config ou build

Exemplos:

```bash
git commit -m "feat(auth): adicionar login com Google"
git commit -m "fix(cart): corrigir cálculo incorreto do total"
git commit -m "docs(README): atualizar instruções de instalação"
```

## 💡 Dicas importantes

* Escreva a mensagem de commit no **imperativo**, como se estivesse dando uma ordem (“Adicionar login”, “Corrigir bug”).
* Use o escopo (`auth`, `profile`, etc.) para indicar a área afetada.
* Combine commits frequentes com pull requests para manter o histórico claro e fácil de revisar.

Seguindo essas práticas, o histórico do projeto se torna **mais transparente, auditável e fácil de navegar**, beneficiando toda a equipe. 🚀