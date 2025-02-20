## 1. Introdução

Este guia descreve como configurar e executar localmente o projeto de planograma da farmácia, que está dividido em dois repositórios separados:

* **Back-end:** Implementado com NestJS, usando Prisma ORM para interação com o banco de dados PostgreSQL.
* **Front-end:** Implementado com Next.js e estilizado com Tailwind CSS.

## 2. Requisitos do Sistema
### 2.1. Requisitos de Software
* **Node.js** versão 18.x ou superior
* **Docker** versão 24.x ou superior (opcional, mas recomendado)
* **PostgreSQL** (mas pode ser rodado via Docker)
* **npm** (gerenciador de pacotes)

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
O servidor estará disponível em http://localhost:8080

### 3.2. Configuração do Front-end
#### 3.2.1 Clonar o Repositório do Front-end
```bash
git clone https://github.com/ifpebj-ti/frontend-planogram.git
cd frontend-planogram
```

#### 3.2.2. Variáveis de Ambiente
Crie um arquivo _.env_ na raiz do projeto seguindo o modelo _.env.example_. As variáveis incluem:
* API_URL: URL do servidor back-end (ex.: http://localhost:8080)

#### 3.2.3. Instalação de Dependências
```bash
npm install
```

#### 3.2.4. Executar o Front-end
```bash
npm run dev
```
A aplicação estará disponível em http://localhost:3000

## 4. Importando Planilhas para Testes
As planilhas para carga inicial de produtos podem ser importadas via funcionalidade de upload do front-end. Acesse o modelo da planilha em: [Modelo Planilha](https://docs.google.com/spreadsheets/d/14LFZ6ciSnvVrWcEvSQz9gVBccA74NV1S/edit?usp=sharing&ouid=106399566503462383624&rtpof=true&sd=true)

## 5. Solução de Problemas Comuns
### 5.1. Erro de Conexão com o Banco de Dados
* Verifique se o banco de dados está em execução e as variáveis de ambiente DATABASE_URL estão corretas.

### 5.2. Conflitos de Portas
* Confira se outras aplicações estão usando as mesmas portas (3000 para o front-end e 8080 para o back-end).

## 6. Execução com Docker
Certifique-se primeiro de que as variáveis de ambiente nos arquivos _.env_ estão corretas para o uso com Docker. Execute para cada um dos repositórios (Back-end e Front-end): 
```bash
docker-compose up --build
```
Após a execução do comando, você poderá acessar a aplicação através do navegador:
* Front-end: http://localhost:3000/
* Back-end: http://localhost:8080/ (não acessível diretamente, mas servindo a API para o front-end)

## 7. Conclusão
Este guia apresenta todas as etapas necessárias para configurar, instalar e executar localmente o projeto de Planograma, com instruções separadas para os repositórios de back-end e front-end. Siga cada passo com atenção, desde a instalação das dependências até a configuração do ambiente, para assegurar que o projeto funcione corretamente.
