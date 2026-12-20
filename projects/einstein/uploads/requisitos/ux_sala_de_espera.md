# Requisitos: A UX Sensorial da Fila de Espera

Ficar olhando para uma tela de celular em branco por 40 minutos com febre é uma experiência terrível. O projeto do PAV transforma a Sala de Espera (Lobby) em um ambiente interativo, informativo e calmante.

## 1. Transparência da Posição (ETV - Estimated Time of Video)
Nenhum sistema prevê exatamente quando o médico vai acabar a consulta atual, mas devemos estimar.

- **A Interface Exibe:** "Você é o **14º** na fila de Clínica Médica."
- **Tempo Estimado:** "Tempo aproximado: 25 a 35 minutos."
- **Comportamento em Tempo Real:** Via WebSocket, a cada vez que o médico atende alguém, o número desce dinamicamente (13º, 12º...) acompanhado de uma animação suave. Isso gera confiança de que o sistema não travou.

*Nota de Engenharia:* Se houver pacientes prioritários (Amarelos) passando na frente (fura-fila invisível), o número do paciente atual **nunca** deve subir na interface (ex: de 14º voltar para 16º gera fúria). Se isso ocorrer, congelamos o número na tela do usuário até que a fila o alcance novamente.

## 2. Coleta de Pré-Consulta (Anamnese Passiva)
Para agilizar o tempo da vídeo-chamada:
- Enquanto aguarda, o App libera formulários extras não obrigatórios:
  - "Está tomando algum remédio no momento?" (Busca na base ANVISA integrada).
  - "Possui alergias?"
  - Upload de fotos (ex: garganta inchada, machucado).
- Tudo preenchido aqui é injetado diretamente no Prontuário do médico via API HL7 FHIR (`Encounter` bundle). Assim, o médico começa a chamada já sabendo todo o contexto.

## 3. Alertas PUSH e Modo Picture-in-Picture
O paciente não precisa ficar com a tela ligada o tempo todo.
- Se o celular for bloqueado, o aplicativo subscreve eventos críticos no FCM/APNs.
- Faltando 3 posições (aprox. 5 minutos), envia: *"Prepare-se: O médico chamará você em breve. Vá para um ambiente iluminado e silencioso."*
- Quando é a vez dele, toca como um telefone (VoIP Callkit no iOS/Android), exigindo que o usuário atenda.
