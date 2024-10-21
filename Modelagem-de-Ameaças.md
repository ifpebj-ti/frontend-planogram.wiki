## 1. Introdução
A modelagem de ameaças identifica vulnerabilidades potenciais e define controles para mitigar riscos associados ao desenvolvimento do planograma, focado na disposição visual de produtos. Baseando-se na metodologia STRIDE, esta modelagem considera cada componente do sistema e analisa as ameaças potenciais.

## 2. Diagrama de fluxo de dados (DFD)
O Diagrama abaixo exemplifica o fluxo de dados do sistema, demonstrando o fluxo de visualização da prateleira.

![](https://github.com/ifpebj-ti/frontend-planogram/blob/main/image/DFD.png)

## 3. Identificação de Componentes do Sistema
A modelagem de ameaças será realizada levando em consideração os componentes:

* API de Planograma: Controla o layout e fluxo de produtos, além de gerenciar entradas e saídas.
* Banco de Dados: Armazena informações de produtos, estoque e layouts.
* Frontend (Interface Web): Interface usada por gerentes de farmácia e funcionários para interagir com o sistema.
* Usuários do Sistema: Administradores e funcionários da farmácia que acessam o sistema para visualizar o estoque e organizar os produtos.

## 4. Análise de Ameaças (STRIDE)
### 4.1 Spoofing (Falsificação de Identidade)
* **Ameaça:** Um atacante pode se passar por um usuário autorizado para acessar o sistema.
* **Cenário:** Alguém tenta acessar o sistema de planograma se passando por um gerente da farmácia.
* **Mitigação:**
    1. Implementar autenticação forte, como autenticação multifator (MFA).
    2. Utilizar tokens JWT para autenticar requisições e garantir que somente usuários legítimos possam realizar ações no sistema.
    3. Monitorar atividades suspeitas, como logins de IPs desconhecidos.

### 4.2 Tampering (Alteração de Dados)
* **Ameaça:** Modificação não autorizada de dados no sistema.
* **Cenário:** Um funcionário tenta modificar registros de produto sem permissão.
* **Mitigação:**
    1. Implementar controle de acesso baseado em papéis (RBAC), garantindo que apenas usuários autorizados possam editar informações críticas como layout e entrada e saída do produto.
    2. Usar logs imutáveis para registrar qualquer alteração nos dados dos produtos e layout.

### 4.3 Repudiation (Repúdio)
* **Ameaça:** Um usuário realiza uma ação e nega sua autoria posteriormente.
* **Cenário:** Um funcionário nega ter alterado o layout de prateleiras ou registros de produtos.
* **Mitigação:**
    1. Manter logs detalhados e protegidos que registram todas as ações dos usuários (quem fez o que e quando).
    2. Garantir que esses logs sejam imutáveis e auditáveis.

### 4.4 Information Disclosure (Divulgação de Informações)
* **Ameaça:** Acesso não autorizado a informações sensíveis.
* **Cenário:** Um usuário não autorizado acessa informações de produtos.
* **Mitigação:**
    1. Implementar controles de acesso rigorosos para garantir que apenas usuários autorizados possam visualizar dados sensíveis.
    2. Garantir que as comunicações entre cliente e servidor utilizem HTTPS (TLS) para evitar a interceptação de dados.

### 4.5 Denial of Service (Negação de Serviço)
* **Ameaça:** O sistema é sobrecarregado, tornando-o indisponível.
* **Cenário:** Um atacante envia múltiplas requisições para a API de planograma, sobrecarregando o sistema e impedindo que funcionários o utilizem.
* **Mitigação:**
    1. Implementar limitação de taxa (rate limiting) para evitar que um usuário ou endereço IP faça muitas requisições em um curto período.
    2. Usar um firewall para bloquear tráfego suspeito e detectar anomalias.

### 4.6 Elevation of Privilege (Elevação de Privilégio)
* **Ameaça:** Um usuário comum consegue elevar seus privilégios para um nível administrativo.
* **Cenário:** Um funcionário normal consegue modificar o produto ou alterar o layout de prateleiras sem a devida permissão.
* **Mitigação:**
    1. Implementar controle de acesso granular, garantindo que os usuários só tenham os privilégios estritamente necessários.
    2. Revisar frequentemente as permissões de usuários para evitar concessões desnecessárias de privilégios.

## 5. Resumo das Ameaças e Medidas de Mitigação
| **Ameaça**                | **Componente Impactado** | **Mitigação**                                                                 |
|-----------------------|----------------------|---------------------------------------------------------------------------|
| _Spoofing_              | API          | Autenticação multifator (MFA), uso de JWTs, monitoramento de acessos       |
| _Tampering_             | API e Banco de Dados  | RBAC, logs imutáveis, validação de permissões                             |
| _Repudiation_           | API e Banco de Dados  | Logs detalhados e protegidos                                              |
| _Information Disclosure_| API e Banco de Dados  | HTTPS, controle de acesso granular                                        |
| _Denial of Service_     | API de Planograma     | Limitação de taxa, firewall, monitoramento de anomalias                   |
| _Elevation of Privilege_| API de Planograma     | Princípio do privilégio mínimo, revisão de permissões                     |


## 6. Conclusão
A modelagem de ameaças STRIDE aplicada ao projeto do planograma identifica potenciais vulnerabilidades em diversas áreas, como autenticação, controle de acesso e proteção de dados. Ao implementar as mitigações sugeridas, o sistema estará mais robusto e preparado para resistir a ataques direcionados, mantendo a segurança e a integridade das informações críticas.

