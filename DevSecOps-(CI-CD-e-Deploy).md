## 1. Introdução
Este documento descreve as práticas de DevSecOps para o projeto de planograma da farmácia, abrangendo o pipeline de CI/CD, automação do deploy, estratégias de monitoramento e práticas de segurança. O foco é garantir a entrega contínua de software seguro e de alta qualidade. 

## 2. Pipeline de CI/CD
O processo de entrega e integração contínua é essencial no ciclo de desenvolvimento de software, pois permite que as equipes desenvolvam, testem e implementem novas funcionalidades de forma rápida e eficiente. Ao adotar essa abordagem, garantimos que todas as entregas atendam a rigorosos critérios de aceitação, o que não apenas aumenta a qualidade do produto final, mas também proporciona uma maior confiança nas versões liberadas. Essa prática ajuda a identificar e corrigir problemas rapidamente, resultando em um desenvolvimento mais ágil e colaborativo.

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/Devsecops.png)

### 2.1 Planejamento
O processo começa com o PO (Product Owner) criando User Stories, que são registradas como issues no GitHub. Essas User Stories descrevem as funcionalidades e requisitos que o sistema deve atender, proporcionando uma visão clara para o time de desenvolvimento. A ferramenta de issues do GitHub ajuda a gerenciar o backlog de tarefas e acompanhar o progresso.

### 2.2 Desenvolvimento
Nesta fase, a equipe de desenvolvimento realiza commits de código em branches específicas, baseadas nas issues criadas. O fluxo segue o GitHub Flow, onde:
* Cada nova funcionalidade ou correção de bug é feita em uma branch separada.
* Após o desenvolvimento, a equipe abre um Pull Request (PR), que será revisado por outros desenvolvedores para garantir a qualidade do código.
* Se aprovado, o código é mesclado ao branch principal (Main).
Esse processo promove uma abordagem colaborativa, permitindo que o código passe por revisão antes de ser integrado à base de código principal.

### 2.3 Testes e Build Pack

Durante o processo de integração contínua, as GitHub Actions são acionadas automaticamente sempre que um novo commit é realizado ou um Pull Request é criado. Elas são responsáveis por automatizar as tarefas de:

* Lint: Validação do estilo de código utilizando ferramentas como o ESLint, que garante que o código segue os padrões definidos.
* SAST (Static Application Security Testing): A análise de segurança estática do código é realizada pelo SonarQube, que verifica vulnerabilidades no código sem executar o sistema.

Após a verificação de estilo e segurança, é feito o build da imagem, pronta para ser utilizada.

A imagem gerada passa por uma série de testes automatizados que garantem a qualidade do sistema:

* Testes Unitários: Verificam o funcionamento correto de unidades individuais de código (funções, classes, etc.).
* Testes de Integração: Avaliam a interação entre diferentes partes do sistema.
* Testes de Sistema (End-to-End): Simulam a experiência do usuário ao utilizar o sistema completo.
* Testes de Performance: Medem o desempenho da aplicação sob diferentes cargas.

Após os testes, a imagem gerada é analisada com o Docker Scout, que realiza uma verificação para garantir que a imagem está segura e não contém vulnerabilidades conhecidas.

O ZAP (Zed Attack Proxy) é utilizado para realizar o DAST, que testa a segurança da aplicação em execução, identificando vulnerabilidades como falhas em autenticação, injeções de SQL, entre outras ameaças dinâmicas.

A imagem aprovada é enviada para o Docker Hub, que serve como um Container Registry, armazenando as versões prontas da aplicação para o deploy.

### 4.1 Deploy e Monitoramento
O deploy da aplicação ocorre na Oracle Cloud, que fornece a infraestrutura necessária para executar a aplicação em produção.
Após o deploy, o sistema entra em fase de monitoramento contínuo com Grafana + Prometheus, uma combinação eficaz para visualização e coleta de métricas. O Prometheus é responsável por coletar dados de performance e uso de recursos da aplicação, como tempo de resposta das APIs, uso de CPU e memória, e taxa de requisições. Esses dados são enviados ao Grafana, que permite a criação de dashboards personalizados e a configuração de alertas para monitoramento em tempo real. Essa abordagem ajuda a rastrear o desempenho, identificar falhas e manter a segurança da aplicação em produção de maneira contínua e proativa.

## 3. Conclusão
Este fluxo de trabalho segue práticas modernas de DevSecOps, onde a segurança é integrada ao ciclo de desenvolvimento desde o início. O uso de ferramentas de automação para testes e análise de segurança garante que a aplicação seja continuamente testada, segura, e pronta para deploy com mínima intervenção manual.