# Regras de Negócio: Elegibilidade, Co-participação e Pre-Auth

Diferente do agendamento marcado (onde o hospital tem dias para validar a carteirinha), o PAV exige validação de pagamento em **segundos**, antes do paciente entrar na fila de espera.

## 1. Fluxo de Autorização Instantânea (TISS)

Para pacientes que acessam via Plano de Saúde:
- A API do PAV chama o Gateway TISS (Orizon) com flag de Urgência (`urgency=true`).
- Se a operadora retornar `ATIVO_ELEGIVEL`, o paciente entra na fila.
- Se a operadora retornar `TIMEOUT` (Operadora Fora do Ar), o risco é assumido diferentemente do presencial.
  - A regra é **exigir um Cartão de Crédito de Caução (Tokenizado)**. 
  - A mensagem exibe: *"Sistema do seu convênio está instável. Por favor, insira um cartão para garantir o atendimento. Só cobraremos caso o convênio negue a cobertura em até 48h."*

## 2. Faturamento Particular (Pré-Autorização)

Para pacientes "Particulares" (Out-of-Pocket):
- O PAV implementa o fluxo de **Pre-Authorization (Hold) no Pagar.me/Stripe**.
- Antes da emissão do ticket na fila, um valor fixo (ex: R$ 350,00) é cativo no limite do cartão do paciente, mas **não capturado**.

### 2.1. Gatilhos de Captura e Estorno
- **Captura Efetiva (Charge):** A transação de captura só é executada no instante em que o médico clica em "Finalizar Atendimento" e o laudo é assinado com certificado digital (ICP-Brasil).
- **Estorno Automático (Void):**
  - Se o paciente desistir da fila (`CANCELLED_BY_PATIENT`), o limite é estornado na mesma hora.
  - Se o médico cancelar a consulta no meio por erro técnico (queda de vídeo) ou risco clínico (mandou para o PS físico), o backend aciona o webhook para `VOID` total.

## 3. Co-participação Dinâmica e Auditoria

Muitos planos corporativos cobram do funcionário uma co-participação por uso de Pronto Socorro (ex: R$ 80,00) para desestimular uso banal.
- O Motor de Regras do PAV consome o contrato do CNPJ do paciente.
- A tela de "Aceite de Termos" é gerada dinamicamente: *"Ao continuar, você concorda com o débito de R$ 80,00 em sua folha de pagamento na empresa [NOME_EMPRESA], conforme regra do plano."*
- Se o paciente não der o aceite (Checkbox LGPD/Financeiro), o token não avança.
