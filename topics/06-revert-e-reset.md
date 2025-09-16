# 🔄 Reset e Revert

Em projetos colaborativos, às vezes é necessário **desfazer alterações**. O Git oferece duas formas principais de fazer isso: **reset** e **revert**. Cada uma tem um uso específico, e entender a diferença é essencial para não perder trabalho importante.

## 🛠️ Git Reset

O **reset** reposiciona o ponteiro do HEAD para um commit específico, podendo alterar a **staging area** e até o diretório de trabalho, dependendo da opção usada.

- **Soft reset** (`--soft`): move o HEAD, mas mantém alterações na staging.  
- **Mixed reset** (padrão): move o HEAD e remove alterações da staging, mas mantém arquivos modificados no diretório.  
- **Hard reset** (`--hard`): move o HEAD e descarta todas as alterações, tanto na staging quanto no diretório de trabalho.

Exemplo:

```bash
# Reposiciona HEAD para o commit anterior, mantendo alterações na staging
git reset --soft HEAD~1

# Reposiciona HEAD e remove alterações da staging, mas mantém arquivos modificados
git reset HEAD~1

# Reposiciona HEAD e descarta todas alterações locais
git reset --hard HEAD~1
```

⚠️ Cuidado: `--hard reset` pode **apagar alterações locais**, então use apenas se tiver certeza de que não precisa delas.

## 🔙 Git Revert

O **revert** cria um **novo commit que desfaz alterações de um commit anterior**. Diferente do reset, ele não altera o histórico existente e é seguro para repositórios compartilhados.

Exemplo:

```bash
# Reverte um commit específico
git revert <hash-do-commit>
```

- Útil para desfazer alterações em produção sem quebrar o histórico.  
- Mantém todos os commits anteriores, criando transparência no histórico do projeto.

💡 **Resumo rápido**:  

- `reset` → muda o histórico local, podendo apagar alterações.  
- `revert` → cria um novo commit para desfazer alterações, seguro para uso em equipes.  

Aprender a usar `reset` e `revert` ajuda a corrigir erros e manter o repositório organizado sem perder o controle do histórico.