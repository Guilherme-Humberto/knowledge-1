# Regras de Negócio: Motor de Filas e Algoritmo de Priorização

O coração do Pronto Atendimento Virtual não é o vídeo, é a Fila de Espera (Queue Engine). O modelo "First In, First Out" (FIFO) puro é ineficiente na saúde. Precisamos de uma **Fila de Prioridade Baseada em Score Dinâmico**.

## 1. Estrutura de Dados (Redis Sorted Sets)

Cada especialidade possui uma fila residente em memória gerida pelo Redis (ex: `queue:pav:clinica_medica`).
- A estrutura utilizada é o `Sorted Set` (`ZADD`, `ZRANGE`, `ZPOPMIN`).
- A ordem de atendimento é ditada por um número real (float) chamado **Priority Score**. Quanto *menor* o score, mais perto de ser atendido o paciente está.

### 1.1. Fórmula do Priority Score
O score inicial de um paciente ao gerar o ticket é o **Timestamp Atual (Epoch em milissegundos)**, subtraído de bônus específicos.

`Score = Current_Timestamp_MS - (Color_Bonus) - (VIP_Bonus)`

- **Color_Bonus (Triagem Clínica):**
  - Verde: 0 ms (Score original).
  - Amarelo: `15 * 60 * 1000` (Ganha 15 minutos virtuais de vantagem sobre pacientes verdes).
- **VIP_Bonus (Clientes Premium/Corporate):**
  - Pacientes do plano Einstein Platinum ganham `10 * 60 * 1000` (10 minutos de vantagem).

*Exemplo Prático:* Se um paciente Amarelo entra agora, o sistema subtrai 15 minutos do timestamp dele. Ele é inserido na fila matematicamente *na frente* de todos os pacientes Verdes que entraram nos últimos 14 minutos.

## 2. SLA de Espera e Timeout (SLA Breach)

O Einstein não permite que pacientes fiquem mofando em filas digitais.

- O sistema Go (Worker) roda um loop a cada 5 segundos analisando os "Top 50" de cada fila.
- Se o `Current_Timestamp - Ticket_Creation_Time > 30 minutos`:
  - O sistema dispara o evento `pav.sla.breached`.
  - A fila entra no estado **"Spillover" (Transbordamento)**.

### 2.2. Ação de Spillover (Acionamento de Backup)
Quando a fila transborda:
1. O backend notifica a parceira de BPO Médico (Rede Terceirizada Validada).
2. Médicos "On-Call" (de sobreaviso em casa) recebem push no celular: *"Surge charge ativado: 3x o valor da remuneração por consulta na próxima 1 hora."*
3. O sistema suspende temporariamente a triagem de casos "Azuis" e exibe no app: *"Devido ao alto volume, estamos atendendo apenas casos Amarelos. Tente novamente mais tarde."*

## 3. Lógica de Abandono (Drop-off e Re-entry)
Se o paciente fechar o aplicativo ou perder a conexão de rede enquanto está na fila:
- O frontend pára de mandar o ping (Heartbeat) no WebSocket.
- Após **3 minutos** sem Heartbeat, o paciente é removido do Redis (`ZREM`) - Status muda para `ABANDONED_IN_QUEUE`.
- **Janela de Retorno Seguro (Grace Period):** Se ele reabrir o app em até 5 minutos, o sistema recupera o ticket original e o reinsere com o timestamp antigo, evitando que ele volte para o final da fila por causa de um túnel de metrô.
