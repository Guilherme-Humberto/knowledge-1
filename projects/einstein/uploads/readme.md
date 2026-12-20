# Projeto Pronto Atendimento Virtual (PAV) 🚑💻

**Workspace:** Einstein  
**Projeto:** Pronto Atendimento Virtual (Squad Telemedicina On-Demand)  
**Versão:** 2.0.0-Enterprise (Q3 - 2027)

## 📖 1. Visão Executiva e Estratégica
O **Pronto Atendimento Virtual (PAV)** é a porta de entrada digital para urgências de baixa complexidade do Hospital Israelita Albert Einstein. Diferente do AutoAgendamento (onde o tempo é determinístico e marcado), o PAV lida com **tempo real, imprevisibilidade de demanda e filas elásticas**. 

O PAV permite que o paciente entre em uma fila de atendimento instantâneo 24/7, passando por uma triagem clínica (enfermagem/IA) e sendo roteado para o primeiro médico plantonista disponível na especialidade adequada (Geral ou Pediatria).

### 1.1. Contexto Clínico e de Produto
Durante epidemias (como surtos de Dengue ou Influenza), o tráfego do PAV pode multiplicar por 10x em questão de minutos. O sistema precisa suportar essa carga sem derrubar a infraestrutura central de PEP (Prontuário Eletrônico), distribuindo a carga entre diferentes *pools* de médicos terceirizados e da casa.

## 🎯 2. KPIs e OKRs Atrelados (Ano Fiscal 2027)
- **OKR 1: Eficiência Operacional e Tempo de Espera (SLA)**
  - KR 1.1: Garantir que 95% dos pacientes vejam um médico em até **15 minutos** após a triagem.
  - KR 1.2: Reduzir a taxa de abandono na fila (Drop-off Rate) para < 8%.
- **OKR 2: Escala e Resiliência**
  - KR 2.1: Suportar até 5.000 pacientes simultâneos no Lobby sem degradação do WebSocket.
  - KR 2.2: Tempo de geração de Token de Vídeo < 100ms.
- **OKR 3: Segurança Clínica**
  - KR 3.1: 100% de precisão no roteamento de classificação de risco (impedir que casos vermelhos fiquem no digital).

## 🏗 3. Stack Tecnológica e Topologia
- **Frontend Clínico (Médico):** React.js (Micro-frontend injetado no PEP).
- **Frontend Paciente:** React Native (Módulo nativo Einstein App).
- **Microserviços Core:** Go (Golang) para o Motor de Filas, Node.js para API Gateway e Triagem.
- **Motor de Filas (State):** Redis Enterprise (Utilizando *Sorted Sets* - `ZADD` para priorização).
- **Streaming WebRTC:** Twilio Programmable Video / LiveKit.
- **Eventos:** Apache Kafka (Topologias de entrada, saída e abandono).
- **Banco de Dados Relacional:** CockroachDB (NewSQL para transações distribuídas e logs de atendimento).

## 🗂 4. Guia de Navegação do Repositório (Para MetisArch)
- `/regras_negocio`: Protocolos de triagem, roteamento, precificação dinâmica e abandono.
- `/arquitetura`: Motor de filas em memória (Go + Redis) e resiliência.
- `/requisitos`: UX do lobby de espera e atualizações em tempo real.
- `/api`: Contratos de WebSockets e REST.
