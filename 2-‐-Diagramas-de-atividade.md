## 1. Controle de Alimentação

Este diagrama detalha o processo diário de alimentação dos animais, incluindo a seleção de lotes, definição da quantidade de ração e registro das operações no sistema.


<img width="1233" height="477" alt="image" src="https://github.com/user-attachments/assets/3fdb9331-66d3-4b41-b156-f26544e1c216" />



### 📝 Detalhamento do Processo

Este diagrama representa o fluxo do processo de alimentação do gado, considerando as interações entre o tratador, o sistema, o banco de dados e o gerente.

### Atores e Responsabilidades:

**Tratador:**  
Acessa o sistema, solicita a listagem de lotes e seleciona o lote a ser tratado. Em seguida, informa a quantidade de ração a ser utilizada e realiza a execução física do trato, que compreende a coleta da ração no silo e a distribuição no cocho.

**Sistema:**  
Solicita ao banco de dados as informações dos lotes disponíveis e as apresenta ao tratador. Após a execução do trato, realiza o registro da operação, garantindo a persistência das informações.

**Banco de Dados:**  
Fornece os dados dos lotes quando solicitado pelo sistema e armazena o registro do trato realizado, assegurando a integridade e rastreabilidade das informações.

**Gerente:**  
Acessa o dashboard do sistema, que consulta o banco de dados e apresenta as informações atualizadas referentes às atividades realizadas.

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