## 1. Introdução

Este guia descreve como configurar e executar o projeto de planograma da farmácia, que está dividido em dois repositórios separados:

* **Back-end:** Implementado com NestJS, usando Prisma ORM para interação com o banco de dados PostgreSQL.
* **Front-end:** Implementado com Next.js e estilizado com Tailwind CSS.

## 2. Requisitos do Sistema
### 2.1. Requisitos de Software
* **Node.js** versão 18.x ou superior
* **Docker** versão 24.x ou superior (opcional, mas recomendado)
* **PostgreSQL** (mas pode ser rodado via Docker)
* **npm** (gerenciador de pacotes)
* **VSCode** com extensões recomendadas:
  * SonarLint
  * ESLint

### 2.2. Requisitos de Hardware
* **Processador** com suporte a virtualização (para rodar containers Docker)
* **Memória RAM:** 8 GB ou superior
* **Espaço em disco:** 10 GB disponível para containers e dados de banco

## 3. Configuração do Ambiente Local
### 3.1. Configuração do Back-end
#### 3.1.1. Clonar o Repositório do Back-end
```bash
git clone https://github.com/ifpebj-ti/backend-planogram.git
cd backend-planogram
```

#### 3.1.2. Variáveis de Ambiente
Crie um arquivo _.env_ na raiz do projeto seguindo o modelo _.env.example_. As variáveis incluem:
* DATABASE_URL: URL de conexão com o banco de dados PostgreSQL
* PORT: Porta na qual a aplicação será executada
* JWT_SECRET: Chave secreta para tokens JWT

#### 3.1.3. Configuração do Banco de Dados
* Configurar o Banco de Dados Localmente:
Caso opte pelo PostgreSQL local, faça o login e crie o banco de dados para o projeto.

* Se estiver utilizando o Docker:
Primeiramente, atente-se a definir as variáveis no _.env_:
  * POSTGRES_USER: Nome de usuário para conexão com o PostgreSQL.
  * POSTGRES_PASSWORD: Senha do usuário PostgreSQL.
  * POSTGRES_DB: Nome do banco de dados a ser utilizado.

O comando abaixo iniciará o banco de dados PostgreSQL e outros serviços necessários.
```bash
docker-compose up -d
```

#### 3.1.4. Instalação de Dependências
```bash
npm install
```

#### 3.1.5. Migração do Banco de Dados
* Executar Migrações:
```bash
npx prisma migrate dev
```

* Execute o comando de seed para popular o banco de dados com dados iniciais:
```bash
npx prisma db seed
```

#### 3.1.6. Executar o Back-end
```bash
npm run dev
```
O servidor estará disponível em http://localhost:3001

### 3.2. Configuração do Front-end
#### 3.2.1 Clonar o Repositório do Front-end
```bash
git clone https://github.com/ifpebj-ti/frontend-planogram.git
cd frontend-planogram
```

#### 3.2.2. Variáveis de Ambiente
Crie um arquivo _.env_ na raiz do projeto seguindo o modelo _.env.example_. As variáveis incluem:
* API_URL: URL do servidor back-end (ex.: http://localhost:3001)

#### 3.2.3. Instalação de Dependências
```bash
npm install
```

#### 3.2.4. Executar o Front-end
```bash
npm run dev
```
A aplicação estará disponível em http://localhost:3000

## 4. Executando Testes
### 4.1. Back-end
```bash
npm run test
```

### 4.2. Front-end
```bash
npm run test
```

## 5. Verificação de Código e Qualidade
### 5.1. ESLint
Para verificar e formatar o código:
```bash
npm run lint
```

### 5.2. SonarQube
Certifique-se de que o SonarQube está configurado e acessível para a execução dos testes de qualidade e segurança. Execute o SonarQube localmente para validar a qualidade do código:

## 6. Importando Planilhas para Testes
As planilhas para carga inicial de produtos podem ser importadas via funcionalidade de upload do front-end ou via script de importação disponível no repositório do back-end.

## 7. Solução de Problemas Comuns
### 7.1. Erro de Conexão com o Banco de Dados
* Verifique se o banco de dados está em execução e as variáveis de ambiente DATABASE_URL estão corretas.

### 7.2. Problemas de Execução de Testes
* Certifique-se de que todas as dependências estão instaladas corretamente e que o banco de dados de teste está configurado.

### 7.3. Conflitos de Portas
* Confira se outras aplicações estão usando as mesmas portas (3000 para o front-end e 3001 para o back-end).

### 7.4. Problemas de CORS (Cross-Origin Resource Sharing)
* Verifique as configurações de CORS no back-end, assegurando que a origem do front-end esteja incluída nas permissões. Utilize middleware apropriado para habilitar CORS no servidor.

## 8. Monitoramento e Logs
* O monitoramento do sistema será feito utilizando Prometheus para coleta de métricas e Grafana para visualização dessas métricas.
* Configuração do Prometheus: Configure o Prometheus para monitorar o back-end e o banco de dados.
* Configuração do Grafana: Adicione o Prometheus como fonte de dados no Grafana e crie dashboards para monitorar o uso de CPU, memória e o tempo de resposta das APIs.

## 9. Execução com Docker
Certifique-se primeiro de que as variáveis de ambiente nos arquivos _.env_ estão corretas para o uso com Docker. Execute para cada um dos repositórios (Back-end e Front-end): 
```bash
docker-compose up --build
```
Após a execução do comando, você poderá acessar a aplicação através do navegador:
* Front-end: http://localhost:3000/
* Back-end: http://localhost:3001/ (não acessível diretamente, mas servindo a API para o front-end)

## 10. Conclusão
Este guia fornece todas as instruções para configurar, instalar e executar o projeto de Planograma com repositórios separados para o back-end e o front-end. Certifique-se de seguir todos os passos, desde a instalação das dependências até a configuração de monitoramento, para garantir que o projeto funcione corretamente.
