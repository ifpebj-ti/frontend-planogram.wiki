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

