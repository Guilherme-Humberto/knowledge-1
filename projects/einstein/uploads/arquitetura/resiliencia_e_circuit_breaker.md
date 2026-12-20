# Arquitetura: Resiliência em Surtos de Demanda

Um Pronto Atendimento Virtual sofre de efeitos de sazonalidade brutais (ex: noites de domingo, inverno pesado, surtos virais repentinos nas escolas). A infraestrutura não pode ceder.

## 1. Circuit Breaker de Triagem (Triage Offloading)
Se a API de classificação do "Protocolo de Manchester" (que usa IA) cair ou começar a demorar mais de 3 segundos para responder:
- O Circuit Breaker abre.
- Todo paciente entra numa matriz de fallback baseada em regras hardcoded estáticas:
  - Idosos (>65) e crianças (<12) recebem tag amarela automaticamente.
  - Adultos (18-64) recebem tag verde automaticamente.
- Ignora-se a otimização fina para garantir que a fila não pare de fluir.

## 2. Controle de Pressão Contrária (Backpressure)
Se a fila global de Clínica Médica atingir **1.500 pacientes simultâneos**, o sistema deve ativar mecanismos de sobrevivência operacional para não sobrecarregar os plantonistas.

### 2.1. Dynamic Throttling
1. O backend altera o layout da tela inicial de acesso do aplicativo.
2. Ao invés do botão verde "Entrar no Pronto Atendimento", surge um alerta amarelo: *"Alta Demanda de Atendimentos. Tempo médio de espera estimado em 2h40."*
3. O botão de entrada requer um checkbox adicional: "Ciente da alta espera".
4. Isso gera uma redução natural da demanda (deflexão voluntária).

### 2.2. O Auto-Routing para Assíncrono (Dermatologia e Alergias)
- Se a inteligência artificial na triagem perceber que a queixa é "mancha na pele" ou "renovação de receita de uso contínuo":
- Ela oferece uma saída lateral (Offramp): *"Sua queixa pode ser resolvida sem fila. Deseja enviar uma foto e formulário e receber a prescrição no seu e-mail em até 12 horas por R$ 90?"*
- Essa estratégia drena da fila síncrona os casos não urgentes que não exigem vídeo ao vivo.

## 3. Graceful Shutdown dos Nodes (Kubernetes)
O Motor de Filas (Worker Go) não pode ser simplesmente reiniciado (rollout) pelo Kubernetes durante um deploy, caso contrário ele "esquece" os pacientes que ele estava processando.
- Os *liveness* e *readiness* probes implementam "Draining".
- Antes do Pod morrer, ele sinaliza "Não recebo mais pacientes", repassa o ponteiro da lista para o novo Pod, e só encerra a thread de forma segura.
