# Arquitetura: WebRTC e Salas de Atendimento Efêmeras

Diferente do AutoAgendamento que cria URLs persistentes, o PAV usa **Salas Efêmeras (Ephemeral Rooms)**. Elas nascem no momento do match médico-paciente e são destruídas minutos após o fim, impedindo invasões futuras.

teste

## 1. Topologia Just-In-Time (JIT)

Os servidores de mídia (Twilio Video API ou LiveKit próprio) só são acionados no momento do "Call". Isso economiza dezenas de milhares de dólares em custos de infraestrutura ociosa.

### 1.1. O Processo de Handshake (Match)

1. O Médico clica em "Atender Próximo Paciente".
2. O Motor de Fila retira o Paciente 1 do Redis (`ZPOPMIN`).
3. O Gateway (NestJS) cria uma "Room" via API da Twilio:

   ```json
   { "UniqueName": "pav-room-88a7b9-1234", "Type": "peer-to-peer", "EmptyRoomTimeout": 5 }
   ```
4. O Backend emite o Token JWT (Access Token) com grant de `VideoGrant` associado ao `RoomName`.
5. O Token é disparado via WebSocket simultaneamente para o Frontend do Médico e para o App do Paciente.
6. Ambos os clientes abrem o SDK WebRTC e conectam-se à malha.

## 2. Ciclo de Vida da Sala (Garbage Collection)

Para evitar vazamento de memória e custos excessivos:

- **EmptyRoomTimeout (5 min):** Se a sala for criada, mas nenhum dos participantes entrar em 5 minutos, a Twilio a destrói automaticamente.
- Desconexão Inesperada (Reconnection Logic):**
  - Se a internet do paciente piscar e ele cair do vídeo, a sala permanece ativa por **3 minutos**.
  - O médico vê uma tela de "Aguardando retorno do paciente...".
  - Se passar de 3 minutos, a sala fecha, a consulta entra em status `TECH_FAILURE`, e o paciente recebe um SMS para retornar à fila prioritária (fura-fila).

## 3. Conformidade e Gravação
- **Gravação (Record):** Configuramos estritamente `RecordParticipantsOnConnect: false`. Telemedicina de urgência no Einstein **não possui gravação de vídeo/áudio** por regras rígidas de Compliance Médico.
- **Log de Conexão:** Apenas a qualidade do feed de mídia (Bitrate, Jitter, Packet Loss) é monitorada no Datadog para defender o hospital contra chargebacks financeiros (ex: paciente dizendo "Não fui atendido porque a tela travou", e os logs provam que a conexão do paciente estava em 3G instável).
