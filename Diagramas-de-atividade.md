# Documentação de Processos: Sistema de Controle Pecuário

Este documento descreve os fluxos de atividades do sistema, mapeando as interações entre os usuários (Tratador e Gerente) e as ações automatizadas do Sistema.

---

## 1. Controle de Alimentação

Este diagrama detalha o processo diário de seleção de dieta, registro de insumos e atualização do painel de controle.

<img width="1024" height="377" alt="controle de alimetação" src="https://github.com/user-attachments/assets/12ee27c1-17d6-4eee-bee9-4e7fcf2c851f" />

### 📝 Detalhamento do Processo
*Este diagrama representa o fluxo da alimentação do gado, do ponto de vista do gerente, tratador e do sistema.*

**Atores e Responsabilidades:**
* **Tratador:** *Seleciona o lote, a dieta e a quantidade, insere no sistema que o gado recebeu o trato e, após essa ação, ele dá o trato para o gado.*
* **Sistema:** *Recebe a informação de que o trato foi dado ao gado e atualiza as informações para o gerente.*
* **Gerente:** *Visualiza que o trato foi dado.*
---

## 2. Registro de Baixas

Este diagrama mapeia o fluxo de identificação e registro de mortalidade de animais, garantindo a baixa correta no sistema e a atualização do rebanho.

<img width="1023" height="372" alt="registro de baixas" src="https://github.com/user-attachments/assets/8e93d26d-15be-4c98-8781-a6d492b70a73" />

### 📝 Detalhamento do Processo
*Este diagrama representa o fluxo da inserção de dados sobre a morte do gado.*

**Atores e Responsabilidades:**
* **Tratador:** *Identifica a morte e o animal morto, seleciona o lote do animal no sistema e registra a sua morte.*
* **Sistema:** *Retorna a lista de animais do lote, recebe e registra a morte, e atualiza os dados para o gerente.*
* **Gerente:** *Recebe os dados de mortalidade do animal e do lote.*
---

## 3. Estrutura de Cálculo de Custo

Este diagrama apresenta como o sistema processa os dados de alimentação e sanidade inseridos no dia a dia para gerar os custos rateados por animal e por lote.

<img width="1017" height="372" alt="Calculo de custo" src="https://github.com/user-attachments/assets/f7b12d22-470a-4403-8ce5-6f9d1007e59e" />

### 📝 Detalhamento do Processo
*Representa o fluxo do cálculo de custo por lote.*

**Atores e Responsabilidades:**
* **Tratador:** *Registra o lote de gado, registra o trato diário e registra periodicamente o controle de sanidade por animal e por lote.*
* **Sistema:** *Verifica o número de animais por lote, calcula o custo diário de alimentação, divide o custo do controle de sanidade, e soma os custos de alimentação, controle sanitário e os impostos de venda de cada animal.*
* **Gerente:** *Recebe os dados de custo por animal e por lote, e o valor líquido de cada animal.*
---