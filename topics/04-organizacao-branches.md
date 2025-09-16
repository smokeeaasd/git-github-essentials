# 🌿 Organização de Branches com GitFlow

Depois de aprender os comandos básicos, é importante entender como organizar seu código em diferentes branches. Isso ajuda a manter o projeto limpo, facilita o trabalho em equipe e evita que alterações experimentais quebrem o código em produção.

👉 Antes de detalhar o fluxo, vale entender a **função de cada tipo de branch**. Algumas são o “coração” do projeto, outras servem como apoio para novas ideias ou correções. Juntas, elas mantêm o desenvolvimento controlado e previsível.

## 🏠 Branches Principais

**`main`**  
A branch `main` contém o código que está em produção, ou seja, a versão que os usuários utilizam. Ela deve sempre estar estável e funcionando corretamente. Nenhuma alteração experimental deve ser feita diretamente aqui.

**`develop`**  
A branch `develop` funciona como a base de desenvolvimento. Todas as novidades e correções testadas em branches de apoio são integradas aqui antes de irem para produção. O código ainda não está em produção, mas deve estar funcional e preparado para receber novas alterações.

## 🛠 Branches de Apoio

**`feature/*`**  
Criada a partir de `develop`, essa branch é usada para desenvolver novas funcionalidades ou mudanças importantes. Trabalhar em uma branch isolada permite que cada desenvolvedor desenvolva sem interferir no código dos outros. Quando a funcionalidade estiver pronta e testada, ela retorna para `develop`.  

**`fix/*`**  
Criada a partir de `develop`, essa branch é utilizada para corrigir problemas menores detectados durante o desenvolvimento. Essas correções ajudam a manter a base de desenvolvimento estável e limpa.  

**`hotfix/*`**  
Criada a partir de `main`, essa branch é destinada a correções urgentes que precisam ir diretamente para produção. Depois de corrigido o problema, as alterações também devem ser integradas em `develop`, garantindo que a correção esteja presente nas próximas atualizações.

## 💡 Fluxo de Trabalho Básico

1. Criar `feature/*` → desenvolver a funcionalidade → testar → integrar em `develop`.  
2. Criar `fix/*` → corrigir problema menor → testar → integrar em `develop`.  
3. Criar `hotfix/*` → corrigir problema urgente em produção → integrar em `main` e também em `develop`.

Seguindo esse fluxo, é possível manter a base de produção estável enquanto novas funcionalidades e correções são desenvolvidas de forma organizada. 🚀

## ⚡ Boas Práticas

- Mantenha branches pequenas e focadas em tarefas específicas.  
- Faça commits claros e frequentes.  
- Nunca altere diretamente a branch `main`.  
- Integre sempre as correções em `develop` para não perder alterações importantes.