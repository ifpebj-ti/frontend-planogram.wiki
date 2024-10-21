## 1. Introdução
### 1.1 Objetivo
O objetivo deste documento é descrever a arquitetura do sistema planograma, com base nos princípios de Clean Architecture, abordando a organização do código em camadas independentes que facilitam a manutenção, testes e evolução da aplicação.

### 1.2 Visão Geral
O sistema de planograma tem como finalidade otimizar a disposição visual e estratégica de produtos em uma farmácia, permitindo a visualização e análise do fluxo de entrada e saída dos produtos, utilizando diferentes camadas de software para manter a separação de responsabilidades.

## 2. Clean Architecture
### 2.1 Visão Geral
A Clean Architecture divide a aplicação em camadas concêntricas que isolam o domínio central do sistema das interfaces externas, visando garantir que mudanças em tecnologias externas (bancos de dados, interfaces de usuário, etc.) não afetem a lógica de negócio.

![](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

As camadas principais da Clean Architecture incluem:

* Entities (Entidades): Representam as regras de negócio mais amplas e independentes da aplicação. São os elementos menos suscetíveis a mudanças externas.
* Use Cases (Casos de Uso): Contêm as regras de negócio específicas e coordenam o fluxo de dados entre entidades e interfaces externas. São afetados apenas por mudanças na lógica da aplicação.
* Interface Adapters: Adaptam os dados entre os casos de uso e as interfaces externas, como bancos de dados ou serviços.
* Frameworks & Drivers: Responsáveis por detalhes de infraestrutura, como bancos de dados, APIs, e outros sistemas externos. São mantidos fora das camadas centrais, lidando apenas com detalhes técnicos.

## 3. Componentes Principais
### 3.1 Front-end (Next.js)
A interface de usuário para o projeto do planograma, implementada em Next.js, permite que o usuário visualize a disposição de produtos, interaja com o fluxo de entrada e saída, e analise o desempenho de cada categoria de produtos.

### 3.2 Back-end (Node.js/NestJS)
O servidor backend é construído utilizando o NestJS, uma estrutura Node.js baseada em arquitetura modular, que implementa os casos de uso e realiza a comunicação com o banco de dados e outros serviços externos.

### 3.3 Banco de Dados (PostgreSQL)
O sistema utiliza um banco de dados relacional PostgreSQL para armazenar informações relacionadas aos produtos, categoria de produtos, prateleiras e fluxo de vendas.

### 3.4 Docker e CI/CD
O projeto usa Docker para garantir que os ambientes de desenvolvimento, teste e produção sejam consistentes, permitindo uma fácil implantação. O CI/CD automatiza a construção, testes e implantação do projeto.

## 4. Diagrama de Container
O Diagrama de Container apresenta uma visão de alto nível da arquitetura do sistema de planograma, demonstrando como os diferentes componentes interagem e se comunicam entre si.
No contexto do user story "Visualizar Prateleiras", o Diagrama de Container abaixo, demonstra como o sistema lida com a exibição das prateleiras e os produtos alocados.

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/DiagramaDeContainers.png)

## 5. Diagrama de Fluxo
O Diagrama de Fluxo de Dados detalha o ciclo de vida das informações e a comunicação entre os componentes do sistema de planograma. Ele descreve como os dados se movem dentro da aplicação quando o usuário interage com o sistema, fornecendo uma visão clara do caminho percorrido por cada requisição, desde a interface até o banco de dados e de volta.
O Diagrama de Fluxo de Dados abaixo, detalha como os dados fluem dentro do sistema para permitir que o operador visualize as prateleiras e seus produtos.

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/DiagramaDeFluxo.png)

## 6. Conclusão
A arquitetura Clean Architecture aplicada ao sistema de planograma garante uma separação clara de responsabilidades, permitindo fácil manutenção, escalabilidade e testes. A flexibilidade oferecida por essa abordagem também facilita a substituição de tecnologias externas sem impactar a lógica central do negócio.
