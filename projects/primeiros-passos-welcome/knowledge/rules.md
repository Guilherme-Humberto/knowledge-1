# Bem-vindo ao MetisArch!

Este workspace introdutório ("Welcome") serve para os primeiros passos e testes do MetisArch.

## Regras de Produto de Exemplo:
- **RN-01 (Validação de Fraude)**: Toda transação deve executar `verifyFraudRisk()` antes da captura para evitar fraude.
- **RN-02 (Maioridade)**: Operações com crédito exigem cliente maior de idade (`age >= 18`).
- **RN-03 (Retentativas)**: Limite máximo de retentativas síncronas é `MAX_RETRIES = 3` com backoff exponencial.