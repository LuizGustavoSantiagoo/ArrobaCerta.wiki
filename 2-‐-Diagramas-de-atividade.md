# Documentação de Processos: Sistema de Controle Pecuário

Este documento descreve os fluxos de atividades do sistema, mapeando as interações entre os usuários (Tratador e Gerente) e as ações automatizadas do Sistema.

---

## 1. Controle de Alimentação

Este diagrama detalha o processo diário de seleção de dieta, registro de insumos e atualização do painel de controle.
<img width="1066" height="424" alt="WhatsApp Image 2026-04-23 at 00 31 58" src="https://github.com/user-attachments/assets/3ed059df-bcab-4d4b-bc47-3ce6545124a9" />


### 📝 Detalhamento do Processo
*Este diagrama representa o fluxo da alimentação do gado, do ponto de vista do gerente, tratador e do sistema.*

**Atores e Responsabilidades:**
* **Tratador:** *Seleciona o lote para o trato. Seleciona o tipo de dieta. Insere a quantidade de alimento no sistema*
Após essa ação, o fluxo se divide, e o tratador prossegue para a execução física obrigatória: Coleta a ração no silo e Coloca a ração no cocho.
* **Sistema:** *Recebe a informação de quantidade e, em paralelo à ação do tratador, realiza o Registro do trato. Em seguida, Atualiza os dados no dashboard.*
* **Gerente:** *Verifica os registros e resultados do dia no painel atualizado.*
---

## 2. Registro de Baixas

Este diagrama mapeia o fluxo de identificação e registro de mortalidade de animais, garantindo a baixa correta no sistema e a atualização do rebanho.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/8c128cee-ba35-4d7f-8247-9a96a555fecc" />


### 📝 Detalhamento do Processo
*Este diagrama representa o fluxo da inserção de dados sobre a morte do gado.*

**Atores e Responsabilidades:**
* **Tratador:** *Identifica a morte e o animal morto, seleciona o animal, confirma o registro de baixa.*
* **Sistema:** *Solicita a lista de animais, exibe a lista de animais, envia uma requisição de baixa para o banco de dados, atualiza a pagina do gerente a recarregar a pagina.*
* **Banco de dados:** *Envia a lista de animais, atualiza o status do animal para morto*
* **Gerente:** *acessa o sistema, Recebe os dados de mortalidade do animal e do lote.*
---

## 3. Estrutura de Cálculo de Custo

Este diagrama apresenta como o sistema processa os dados de alimentação e sanidade inseridos no dia a dia para gerar os custos rateados por lote, por animal e por dia.

<img width="1230" height="586" alt="image" src="https://github.com/user-attachments/assets/7ba6434d-6e7c-4bd2-86a0-6efc2cbdca6b" />


### 📝 Detalhamento do Processo
*Representa o fluxo do cálculo de custo.*

**Atores e Responsabilidades:**
* **Tratador:** *Registra o lote de gado, registra o trato diário e registra periodicamente o controle de sanidade por animal e por lote.*
* **Banco de dados:** *Disponibiliza todos os dados necessários para o cálculo de custos.*
* **Sistema:** *Verifica o número de animais por lote, soma todos os custos do lote e faz a divisão pelo número de animais e pelo número de dias na propriedade.*
* **Gerente:** *Recebe os dados de custo por animal e por lote, e o valor líquido de cada animal.*
---