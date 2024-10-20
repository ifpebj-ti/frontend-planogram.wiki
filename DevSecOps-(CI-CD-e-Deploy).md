## 1. Introdução
Este documento descreve as práticas de DevSecOps para o projeto de planograma da farmácia, abrangendo o pipeline de CI/CD, automação do deploy, estratégias de monitoramento e práticas de segurança. O foco é garantir a entrega contínua de software seguro e de alta qualidade. 

## 2. Pipeline de CI/CD
O processo de entrega e integração contínua é essencial no ciclo de desenvolvimento de software, pois permite que as equipes desenvolvam, testem e implementem novas funcionalidades de forma rápida e eficiente. Ao adotar essa abordagem, garantimos que todas as entregas atendam a rigorosos critérios de aceitação, o que não apenas aumenta a qualidade do produto final, mas também proporciona uma maior confiança nas versões liberadas. Essa prática ajuda a identificar e corrigir problemas rapidamente, resultando em um desenvolvimento mais ágil e colaborativo.

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Faws.amazon.com%2Fpt%2Fdocker%2F&psig=AOvVaw2YVY8BoNKOLOUyZehUpz6D&ust=1729478852543000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCMj6-vb4m4kDFQAAAAAdAAAAABAE)

### 2.1 Planejamento
	A 

Construir: Compilar o código e suas dependências.
Testar: Executar testes unitários e de integração para garantir que as mudanças não quebrem a funcionalidade existente.
Validar: Verificar o estilo do código e a qualidade usando ferramentas como ESLint, Prettier e SonarQube.
Segurança: Realizar testes de segurança com o OWASP ZAP para identificar vulnerabilidades.
Ferramentas:
GitHub Actions: Para configurar o fluxo de trabalho de CI, acionando o pipeline em eventos como push e pull request.
