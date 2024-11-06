# Processo de Criação dos Testes Unitários

### 1. Configuração do Ambiente de Testes

Primeiramente, configuramos o ambiente de desenvolvimento para que os testes unitários pudessem ser executados de forma isolada:

- Configuramos o **Jest** para executar os testes unitários, utilizando **mocks** para simular as dependências da aplicação. Essa configuração foi feita no arquivo `jest.config.js` e permite que os testes executem sem a necessidade de um banco de dados real. Os **mocks** substituem as interações com o banco de dados, garantindo que o comportamento do código seja validado de forma isolada, sem interferir no ambiente de desenvolvimento. Isso assegura que a lógica da aplicação seja testada com precisão e segurança, preservando a integridade do banco de dados real.

### 2. Estrutura de Pastas para Testes

Criamos uma estrutura de pastas dentro da pasta `test` para organizar os testes conforme os módulos do sistema:

- **test/category**: Para testes do módulo de categoria.
- **test/product**: Para testes do módulo de produto.
- **test/shelf**: Para testes do módulo de prateleira.
- **test/user**: Para testes do módulo de usuário.

Cada pasta contém arquivos de teste (`*.spec.ts`) específicos para as funcionalidades testadas em cada módulo.

### 3. Desenvolvimento dos Testes Unitários

Desenvolvemos os testes unitários para cada módulo, focando nas funções principais e utilizando mocks para isolar dependências. Abaixo estão os passos para cada teste:

- **Mocking de Dependências**: Utilizamos mocks para simular dependências e garantir que cada função pudesse ser testada de forma isolada.
- **Escrita dos Cenários de Teste**: Para cada função, criamos cenários de sucesso e de erro para garantir que a função respondesse corretamente a diferentes entradas.

**Exemplo de Comando para Executar um Teste Unitário de Categoria**:
  ```bash
  npm test test/category.service.spec.ts
  ```

### 4. Execução e Validação dos Testes

Executamos os testes unitários e validamos os resultados, utilizando comandos para rodar os testes em diferentes modos. Cada comando foi usado conforme a necessidade:

- **Execução Completa dos Testes Unitários**
  ```bash
  npm test
  ```

- **Execução em Modo Watch** (monitorando alterações em arquivos durante o desenvolvimento):
  ```bash
  npm run test:watch
  ```

- **Cobertura de Testes**
  ```bash
  npm run test:coverage
  ```
  Esse comando gerou um relatório detalhado sobre a cobertura de código, indicando as áreas que já haviam sido testadas e aquelas que ainda precisavam de testes adicionais.

### 5. Revisão e Refatoração dos Testes

Após a execução inicial, revisamos os testes para garantir que todos os cenários estavam contemplados e refatoramos onde necessário para melhorar a clareza e a eficiência dos testes.
