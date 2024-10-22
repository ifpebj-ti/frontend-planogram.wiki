## 1. Introdução
Este documento apresenta o Modelo Entidade-Relacionamento (ER) para o sistema de Planograma de Farmácia. O objetivo do modelo é fornecer uma visão clara da estrutura de dados do sistema, descrevendo as entidades, seus atributos e os relacionamentos entre elas. Este modelo serve como base para a implementação do banco de dados relacional que dará suporte ao sistema.

## 2. Escopo
O sistema de Planograma tem como objetivo gerenciar a organização de produtos nas prateleiras da farmácia, registrando informações sobre o fluxo de entrada e saída dos produtos por slots, bem como o layout das prateleiras.

## 3. Diagrama Entidade-Relacionamento (ER)

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/ER-planograma.png)

## 4. Descrição das Entidades e Atributos
### 4.1. Usuário
* **Descrição:** Representa os usuários que acessam o sistema, como gerentes e funcionários.
* **Atributos:**
  * ID (PK): Identificador único do usuário.

### 4.2. Produto
* **Descrição:** Representa os produtos que são organizados nas prateleiras.
* **Atributos:**
  * ID (PK): Identificador único do usuário.

## 5. Relacionamentos
### 5.1. Relacionamento Usuário - Movimentação de Produto
* **Descrição:** Um usuário pode realizar várias movimentações de produtos.
* **Relacionamento:** Um-para-Muitos.
* **Detalhes:** Cada movimentação de produto deve ser associada a um único usuário, mas um usuário pode realizar várias movimentações.

## 6. Regras de Negócio
### 6.1. Regra de Negócio para Movimentação
* **Descrição:** Somente usuários com permissão de administrador podem registrar movimentações de entrada ou saída em prateleiras específicas.
* **Regra:** O sistema deve verificar o tipo de usuário antes de permitir a movimentação de produtos.

## 7. Conclusão
Este documento apresenta o modelo de dados necessário para a implementação do sistema de planograma de farmácia, detalhando as entidades, atributos e os relacionamentos para garantir a integridade das informações. Ao seguir este modelo, espera-se que o sistema atenda aos requisitos funcionais e de segurança, proporcionando uma base sólida para o desenvolvimento do banco de dados relacional.