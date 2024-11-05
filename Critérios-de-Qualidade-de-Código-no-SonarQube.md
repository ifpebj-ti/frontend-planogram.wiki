## 1. Introdução
Este documento descreve as Quality Gates definidas para o projeto do planograma, com o objetivo de garantir a qualidade do código e a segurança do sistema. As Quality Gates são implementadas no SonarQube, uma ferramenta de análise contínua de código que avalia a qualidade do código e a segurança de projetos de software.

## 2. Definições de Quality Gates no SonarQube
As seguintes condições foram estabelecidas como parte das Quality Gates no SonarQube:

#### 1. Cobertura de Testes
* **Requisitos:** Mínimo de 65% de cobertura de código.
* **Objetivo:** Garantir que a maioria do código esteja sendo testada, reduzindo a chance de bugs.

#### 2. Densidade de Bugs
* **Requisitos:** Zero bugs críticos e altos.
* **Objetivo:** Garantir que o código não contenha falhas que possam impactar gravemente a funcionalidade.

#### 3. Densidade de Vulnerabilidades
* **Requisitos:** Zero vulnerabilidades de alta e crítica.
* **Objetivo:** Garantir que o código esteja livre de problemas de segurança.

#### 4. Code Smells
* **Requisitos:** Máximo de 10% de code smells.
* **Objetivo:** Melhorar a legibilidade e a qualidade do código.

#### 5. Duplicação de Código
* **Requisitos:** Máximo de 10% de duplicação.
* **Objetivo:** Minimizar a duplicação para facilitar a manutenção.

#### 6. Complexidade Ciclomática
* **Requisitos:** Máximo de 10 por função/método.
* **Objetivo:** Controlar a complexidade para facilitar a leitura e manutenção do código.

## 3. Revisões e Atualizações
Este documento deve ser revisado periodicamente e atualizado conforme necessário para refletir mudanças nos requisitos do projeto ou nas práticas de desenvolvimento.

## 4. Conclusão
As Quality Gates no SonarQube são essenciais para garantir a qualidade do código no projeto do planograma. O cumprimento dessas condições ajudará a reduzir bugs, melhorar a segurança e facilitar a manutenção do sistema.