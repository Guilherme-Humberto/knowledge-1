# Regras de Negócio: Triagem e Classificação de Risco (Manchester Adaptado)

No Pronto Atendimento físico, a triagem é feita por enfermeiros avaliando sinais vitais. No PAV, a triagem (Triage) é um fluxo algorítmico baseado em questionários estruturados cruzados com IA Clínica, atuando como um filtro de segurança.

## 1. O Filtro de Elegibilidade Clínica (Red Flags)

A telemedicina não serve para infartos ou AVCs. O sistema deve identificar e expulsar riscos de morte iminente antes mesmo da fila de espera.

### 1.1. Palavras-Chave e Sintomas Bloqueadores
Se o paciente reportar no campo de texto livre ou nas checkboxes qualquer dos sintomas abaixo, a IA de triagem aciona o *Hard Stop*:
- "Dor no peito irradiando para braço"
- "Perda de consciência", "Desmaio", "Convulsão"
- "Falta de ar severa", "Lábios roxos"
- "Dificuldade de fala súbita"

### 1.2. Ação do Sistema no Hard Stop (Protocolo Vermelho)
1. O backend bloqueia a emissão do ticket de fila (`HTTP 403 Forbidden - CLINICAL_RISK`).
2. A tela do app fica inteiramente vermelha.
3. Um alerta sonoro toca e exibe: **"ATENÇÃO: Seus sintomas indicam uma emergência médica grave. O atendimento virtual não é seguro. Dirija-se imediatamente ao Pronto-Socorro mais próximo ou ligue 192 (SAMU)."**
4. Um evento é disparado no Kafka (`clinical.emergency.detected`) e um atendente do Einstein tenta contato ativo via telefone em 3 minutos para garantir a segurança do paciente.

## 2. A Classificação de Cores (Priorização)

Para pacientes aprovados no filtro inicial, o sistema atribui uma cor baseada em um algoritmo adaptado do Protocolo de Manchester.

- **AMARELO (Urgência Virtual):** Febre alta (>39º), dor abdominal intensa. Paciente ganha bônus de prioridade na fila (ver Motor de Filas).
- **VERDE (Pouco Urgente):** Resfriado leve, dor de garganta, alergias cutâneas, renovação de receita. Flui para a fila normal.
- **AZUL (Não Urgente / Dúvidas):** Roteado para a fila de "Enfermagem Orientadora" antes de gastar o tempo de um médico, podendo ser resolvido sem consulta médica formal.

## 3. Roteamento por Idade e Especialidade
- **Pacientes < 18 anos:** Automaticamente forçados para a fila de `PEDIATRIA_ON_DEMAND`. Requer validação do vínculo do responsável legal (CPF do Titular logado).
- **Pacientes >= 18 anos:** Roteados para `CLINICA_MEDICA_GERAL`.

## 4. Auditoria Médica e Reclassificação (Step-up)
Se o médico, durante o vídeo, perceber que a condição é grave:
- Ele clica no botão "Acionar Remoção".
- O sistema encerra a vídeo-chamada, gera o laudo de pré-atendimento, isenta a cobrança do cartão de crédito do paciente, e notifica a central de ambulâncias do Einstein caso o paciente possua cobertura de resgate domiciliar ativa.
