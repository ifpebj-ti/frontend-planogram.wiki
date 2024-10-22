## 1. Introdução
Este documento apresenta o Modelo Entidade-Relacionamento (ER) para o sistema de Planograma de Farmácia. O objetivo do modelo é fornecer uma visão clara da estrutura de dados do sistema, descrevendo as entidades, seus atributos e os relacionamentos entre elas. Este modelo serve como base para a implementação do banco de dados relacional que dará suporte ao sistema.

## 2. Escopo
O sistema de Planograma tem como objetivo gerenciar a organização de produtos nas prateleiras da farmácia, registrando informações sobre o fluxo de entrada e saída dos produtos por slots, bem como o layout das prateleiras.

## 3. Diagrama Entidade-Relacionamento (ER)

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/Diagrama-ER.png)

## 4. Descrição das Entidades e Atributos
### 4.1. Usuário
* **Descrição:** Representa os usuários que acessam o sistema, como gerentes (admin) e funcionários (common).
* **Atributos:**
  * ID (PK): Identificador único do usuário.
  * nome: Nome completo do usuário.
  * email: Endereço de email do usuário.
  * senha: Senha do usuário (armazenada de forma segura).
  * nivel_de_acesso: Nível de acesso do usuário, que pode ser admin ou common.

### 4.2. Produto
* **Descrição:** Representa os produtos que são organizados nas prateleiras por slot/categoria.
* **Atributos:**
  * ID (PK): Identificador único do produto.
  * nome: Nome do produto.
  * id_categoria (FK): Referência ao categoria/slot ao qual o produto pertence.
  * categoria: Descrição da categoria à qual o produto pertence.
  * preco: Preço unitário do produto.
  * fornecedor: Nome do fornecedor responsável pelo fornecimento do produto.
  * venda_por_dia: Quantidade média de vendas diárias do produto, usada para análises de desempenho.

### 4.3. Categoria/Slot
* **Descrição:** Representa as categorias que os produtos são organizados.
* **Atributos:**
  * ID (PK): Identificador único da categoria.
  * nome: Nome da categoria/slot.
  * venda_total_dia: Quantidade total de venda diária de todos os produtos na categoria/slot.
  * id_prateleira (FK): Referência a prateleira ao qual a categoria está alocada.

### 4.4. Prateleira
* **Descrição:** Representa as prateleiras que as categorias/slots são organizados.
* **Atributos:**
  * ID (PK): Identificador único da prateleira.
  * nome: Nome da prateleira para fácil identificação no sistema.

## 5. Relacionamentos
### 5.1. Relacionamento Usuário - Produto
* **Descrição:** Um usuário pode cadastrar vários produtos.
* **Relacionamento:** Um-para-Muitos.
* **Detalhes:** Cada usuário pode cadastrar vários produtos, mas cada produto é cadastrado por apenas um usuário.

### 5.2. Relacionamento Usuário - Slot/Categoria
* **Descrição:** Um usuário pode criar e gerenciar várias categorias/slots para organização de produtos.
* **Relacionamento:** Um-para-Muitos.
* **Detalhes:** Um usuário pode criar e gerenciar múltiplos slots/categorias, mas cada slot/categoria é criado por apenas um usuário.

### 5.3. Relacionamento Produto - Slot/Categoria
* **Descrição:** Um slot/categoria pode conter vários produtos.
* **Relacionamento:** Um-para-Muitos.
* **Detalhes:** Cada slot/categoria pode conter vários produtos, mas cada produto pertence a apenas um slot/categoria.

### 5.4. Relacionamento Slot/Categoria - Prateleira
* **Descrição:** Uma prateleira pode possuir vários slots/categorias.
* **Relacionamento:** Um-para-Muitos.
* **Detalhes:** Cada prateleira pode conter vários slots/categorias, mas cada slot/categoria pertence a uma única prateleira.

## 6. Conclusão
Este documento apresenta o modelo de dados necessário para a implementação do sistema de planograma de farmácia, detalhando as entidades, atributos e os relacionamentos para garantir a integridade das informações. Ao seguir este modelo, espera-se que o sistema atenda aos requisitos funcionais e de segurança, proporcionando uma base sólida para o desenvolvimento do banco de dados relacional.