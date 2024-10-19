## 1. Introdução
### 1.1 Objetivos
Este documento visa fornecer uma descrição dos requisitos para o Planograma das Farmácias Cavalcante. Através dele, o cliente poderá entender as funcionalidades do projeto, enquanto os desenvolvedores terão uma visão clara de como implementá-las.

### 1.2 Escopo
O planograma para farmácias visa desenvolver uma ferramenta simples e eficiente para organizar produtos em prateleiras, permitindo visualizar os slots de produtos com indicadores visuais (verde, amarelo, vermelho) e registrar entradas e saídas de forma prática. O sistema não terá integração com sistemas externos ou funcionalidades avançadas de análise. O foco principal é garantir a organização eficiente dos produtos e a visualização clara do layout da farmácia.

## 2. Descrição Geral
### 2.1 Perfis de Usuários
O sistema apresenta dois perfis de usuários diferenciados pelas funcionalidades a que tem acesso. Cada nível hierárquico adiciona novas funcionalidades, tornando o perfil de nível superior uma extensão do anterior.

* Usuário Admim: dd
* Usuário Comun : aa

### 2.2 Requisitos Funcionais
#### 2.1.1 User Stories
1. Listar Produtos

### 2.3 Requisitos Não Funcionais
#### 2.3.1 Desempenho
O sistema deve suportar até 100 usuários simultâneos sem degradação de desempenho.

#### 2.3.2 Segurança
O sistema deve ser restrito apenas para usuários devidamente cadastrados.

#### 2.3.3 Usabilidade
O sistema deve ser intuitivo e fácil de usar, com um tempo de aprendizado inferior a 1 hora para novos usuários.
O sistema deve ser extremamente simples e rápido, permitindo que os operadores atualizem as prateleiras e registrem as movimentações dos produtos com o mínimo de esforço.

#### 2.3.4 Escalabilidade
O sistema deve ser capaz de suportar a adição de novos produtos sem necessidade de reestruturação.

#### 2.3.5 Compatibilidade
O sistema deve ser acessível em navegadores modernos (Chrome, Firefox, Safari).

#### 2.3.6 Responsividade
O sistema deve funcionar bem tanto em desktops quanto em tablets para permitir fácil uso na farmácia.
