# Documentação de Processos: Sistema de Controle Pecuário

Este documento descreve os fluxos de atividades do sistema, mapeando as interações entre os usuários (Tratador e Gerente) e as ações automatizadas do Sistema.
<img width="1233" height="478" alt="Captura de tela 2026-04-30 020041" src="https://github.com/user-attachments/assets/3835c2a7-9eb8-48a7-a77a-bb01928d0df0" />

---

## 1. Controle de Alimentação

Este diagrama detalha o processo diário de seleção de dieta, registro de insumos e atualização do painel de controle.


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

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/719144bf-0a5e-4975-8dba-a237a57b03cc" />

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

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/a1bb6dc2-fec5-44cf-b572-b5f5c3c114cc" />

### 📝 Detalhamento do Processo
*Representa o fluxo do cálculo de custo.*

**Atores e Responsabilidades:**
* **Tratador:** *Registra o lote de gado, registra o trato diário e registra periodicamente o controle de sanidade por animal e por lote.*
* **Banco de dados:** *Disponibiliza todos os dados necessários para o cálculo de custos.*
* **Sistema:** *Verifica o número de animais por lote, soma todos os custos do lote e faz a divisão pelo número de animais e pelo número de dias na propriedade.*
* **Gerente:** *Recebe os dados de custo por animal e por lote, e o valor líquido de cada animal.*
---