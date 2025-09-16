# 🧳 Stash: Guardando Alterações Temporárias

Às vezes você está trabalhando em algo, mas precisa mudar rapidamente de branch ou lidar com uma emergência sem perder suas alterações atuais. O **stash** permite salvar essas mudanças temporariamente e retomá-las depois.

## Como usar o Stash

1. Salvar alterações não finalizadas:  
```bash
git stash
```

2. Listar stashes salvos:  
```bash
git stash list
```

3. Aplicar o stash mais recente de volta ao diretório de trabalho:  
```bash
git stash apply
```

4. Remover um stash após aplicar (ou descartar se não precisar mais):  
```bash
git stash drop
```

5. Aplicar e remover ao mesmo tempo:  
```bash
git stash pop
```

## Exemplos práticos

- Você começou a implementar uma feature, mas precisa corrigir um bug urgente em outra branch:  
```bash
git stash          # guarda suas alterações atuais
git checkout main  # muda para a branch principal
# corrige o bug e faz commit
git checkout minha-feature
git stash pop      # recupera suas alterações temporárias
```

## Dicas importantes

- Use stash para **não perder trabalho em andamento**.  
- Evite acumular muitos stashes sem aplicar, para não se confundir.  
- Combine com commits frequentes e Pull Requests para manter o histórico organizado.  

Stash é uma ferramenta simples, mas poderosa, que ajuda a gerenciar interrupções e mudanças de contexto sem comprometer o fluxo do seu trabalho. 🚀