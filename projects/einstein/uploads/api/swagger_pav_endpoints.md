# Contratos OpenAPI (API V2.0 - PAV Core)

Devido à natureza síncrona, a API mescla conexões HTTP RESTful com WebSockets.

## 1. Geração de Ticket (Entrar na Fila)

`POST /api/v2/pav/queue/tickets`

**Request Payload:**
```json
{
  "patient": {
    "profile_id": "uuid-v4-1234",
    "dependent_id": null
  },
  "triage_data": {
    "chief_complaint": "Febre e tosse há 3 dias",
    "color_classification": "GREEN",
    "ai_risk_score": 12.5
  },
  "billing": {
    "type": "CREDIT_CARD",
    "pre_auth_token": "ptk_9988776655"
  }
}
```

**Response (`201 Created`):**
```json
{
  "ticket_id": "tkt_8a7b6c5d",
  "queue_name": "CLINICA_MEDICA_ADULTO",
  "initial_position": 42,
  "estimated_wait_seconds": 1500,
  "websocket_url": "wss://ws.pav.einstein.br/lobby?ticket=tkt_8a7b6c5d",
  "status": "WAITING_IN_QUEUE"
}
```

## 2. Eventos de WebSocket (Client -> Server)

Uma vez conectado via `wss://`, a comunicação flui em JSON text frames.

**Evento Emitido pelo Client (Heartbeat):**
```json
{
  "action": "ping",
  "ticket_id": "tkt_8a7b6c5d",
  "timestamp": 1698765432000
}
```

**Evento Emitido pelo Server (Match Feito):**
```json
{
  "event": "DOCTOR_READY",
  "data": {
    "room_name": "pav-room-88a7b9-1234",
    "access_token": "eyJhbGciOiJIUzI1NiIsInR...",
    "doctor": {
      "name": "Dra. Carolina Silva",
      "crm": "SP-99887"
    }
  }
}
```

## 3. Abandonar Fila (Opt-Out)

`POST /api/v2/pav/queue/tickets/{ticket_id}/cancel`

Útil para quando o paciente desiste e vai para um PS físico.

**Response (`200 OK`):**
- Aciona o estorno (Void) automático na adquirente.
- Deleta o `user_id` do ZSET no Redis.
