# Modelo do Banco de Dados

Este documento descreve a estrutura do banco de dados do sistema Arrobacerta. O banco foi modelado para controlar informações sobre o gado, usuários do sistema, alimentação, controle sanitário e organização dos animais em grupos, facilitando na criação de cálculos para o gestor dos gados que é o foco do sistema.

<img width="1131" height="788" alt="image" src="https://github.com/user-attachments/assets/0826df13-2bbe-4395-a239-8db269410be0" />

## Tipos Personalizados (Enums)

O banco de dados utiliza os seguintes tipos enumerados para padronizar os registros:

* **user_role_enum**: Define o nível de acesso do usuário (`NONE`, `manager`, `employee`).
* **photo_type**: Categoriza o tipo de imagem armazenada (`none`, `death_photo`, `food_photo`, `user_photo`).
* **sanity_type**: Classifica o tipo de controle sanitário aplicado (`vaccine`, `medical_treatment`).
* **cow_state**: Indica a situação atual do animal (`death`, `active`, `saled`).

---

## Tabelas e Suas Funções

### 1. users (Usuários)
Armazena as credenciais e informações dos usuários que operam o sistema (gerentes e funcionários).
* **Campos principais**: `id`, `name`, `email`, `password`, `role`.

### 2. cows (Gado/Animais)
É a tabela central do sistema para o cadastro dos animais. Registra informações financeiras, ciclo de vida e estado atual de cada cabeça de gado.
* **Campos principais**: `id`, `race` (raça), `purchase_value` (valor de compra), `sale_price` (preço de venda), `state` (estado atual), datas importantes (`purchase_date`, `sale_date`, `death_date`), além do motivo do óbito (`death_reason`) caso aplicável.

### 3. groups (Grupos)
Permite a organização do gado em diferentes lotes ou rebanhos, facilitando o manejo coletivo.
* **Campos principais**: `id`, `group_name`.

### 4. cow_group (Relação Gado-Grupo)
Tabela de junção que gerencia o relacionamento entre os animais e os grupos. Como um animal pode passar por diferentes grupos e um grupo tem vários animais, esta tabela resolve a relação de muitos-para-muitos.
* **Campos principais**: `id`, `cow_id`, `group_id`.

### 5. foods (Alimentos)
Catálogo dos tipos de ração ou suplementos disponíveis para o rebanho, juntamente com seu valor (custo ou valor nutricional).
* **Campos principais**: `id`, `food_name`, `value`.

### 6. food_times (Horários de Alimentação)
Registra os eventos de alimentação, especificando a data/hora exata e a quantidade de alimento fornecida.
* **Campos principais**: `id`, `date_time`, `amount_food`.

### 7. food_time_user (Registro Completo de Alimentação)
Tabela de relacionamento complexo que une todas as informações de um evento de alimentação. Ela documenta de forma precisa: qual usuário alimentou qual grupo de animais, usando qual alimento, e em qual momento.
* **Campos principais**: `id`, `user_id`, `group_id`, `food_id`, `time_id`.

### 8. photos (Fotos)
Sistema centralizado para armazenamento de imagens. Pode guardar fotos de perfil dos usuários, fotos de animais (vivos ou registros de óbito) ou fotos relacionadas à alimentação.
* **Campos principais**: `id`, `photo_name`, `photo_local` (caminho do arquivo), `type`, além das chaves estrangeiras opcionais `cow_id` e `user_id`.

### 9. sanity_controls (Controle Sanitário)
Registra aplicações de vacinas ou tratamentos médicos. O design desta tabela é flexível, permitindo que um tratamento seja registrado para um animal específico ou para um grupo inteiro.
* **Campos principais**: `id`, `sanity` (tipo de tratamento), `description`, `value` (custo ou dosagem), e as chaves estrangeiras opcionais `group_id` e `cow_id`.

---

## Relacionamentos do Sistema

A arquitetura do banco de dados baseia-se nas seguintes relações entre as entidades:

* **Gerenciamento de Animais**: Cada animal (`cows`) está vinculado a um usuário (`users`), indicando quem o registrou ou quem é o responsável direto. Os animais são organizados em grupos (`groups`) através da tabela intermediária `cow_group`.
* **Sistema de Alimentação**: O processo de alimentação é o relacionamento mais abrangente do sistema. A tabela `food_time_user` atua como um registro histórico que conecta um funcionário (`users`), um lote de gado (`groups`), o tipo de ração (`foods`) e a quantidade/horário (`food_times`).
* **Saúde e Manejo**: O controle sanitário (`sanity_controls`) pode ser aplicado de forma individual (relacionando-se diretamente ao `id` da tabela `cows`) ou de forma coletiva (relacionando-se ao `id` da tabela `groups`).
* **Anexos e Mídia**: A tabela de fotos (`photos`) é polimórfica em sua essência de negócio. Dependendo do tipo de foto (`photo_type`), ela fará referência a um usuário específico (`user_id`) ou a um animal específico (`cow_id`).