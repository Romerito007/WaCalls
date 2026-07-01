# Auditoria técnica — WhatsApp Calls: `core-gateway-whatsapp` vs `Romerito007/WaCalls`

Data da auditoria: 2026-07-01.

## Escopo, premissas e limitação importante

Esta auditoria foi solicitada para comparar o projeto principal `core-gateway-whatsapp` com a referência funcional `https://github.com/Romerito007/WaCalls`.

**Limitação do checkout atual:** neste ambiente só existe o repositório `WaCalls` em `/workspace/WaCalls`; não há checkout local de `core-gateway-whatsapp` e buscas por `core-gateway-whatsapp`, `WacSessionHandler`, `WHATSAPP_CALLS_ENABLED`, `/calls/start`, `/calls/webrtc`, `/calls/state` e `/calls/events` não encontraram esses artefatos no workspace. Portanto, a auditoria abaixo separa claramente:

1. **Referência funcional constatada no WaCalls**: evidência direta por arquivo/função.
2. **Critérios objetivos para auditar o core-gateway-whatsapp**: o que deve existir para não ser stub.
3. **Diagnóstico esperado do core se ele contém apenas os endpoints/logs citados no pedido**: deve ser validado no checkout correto do core.

Nenhum código de aplicação foi alterado. A única saída produzida é este relatório Markdown.

## Sumário executivo

O `WaCalls` contém uma implementação praticamente ponta-a-ponta de chamadas WhatsApp Web não oficiais em Go: endpoints HTTP, registry por sessão, bridge WebRTC, `CallManager`, parsing/building de stanzas `<call>`, relay ack, STUN/SCTP relay, SRTP/RTP e codec MLow puro Go. A pilha é conectada ao `whatsmeow.Client` por um adaptador `internal/wa.Socket` que implementa `core.VoipSocket`.

Para o `core-gateway-whatsapp`, o pedido sugere que já existem feature flag, `CallManager`, rotas `/calls/start`, `/calls/webrtc`, `/calls/state`, `/calls/events`, integração com `WacSessionHandler` e logs como `WHATSAPP_CALL_OUTGOING_BEGIN/SENT`. Sem o checkout do core, não é possível confirmar linha a linha. Se a implementação atual do core apenas cria `callId`, atualiza estado local e emite logs/eventos HTTP sem enviar stanzas reais pelo `whatsmeow.DangerousInternals`, então ela deve ser classificada como **stub/esqueleto** para chamadas reais.

Estimativa baseada no contraste com WaCalls: se o core tem apenas API/estado/logs, ele representa cerca de **10% a 20%** da implementação necessária; faltam **80% a 90%**, principalmente protocolo `<call>` real, relay/media e bridge WebRTC.

## 1. O que já funciona hoje

### No WaCalls, comprovado

- O servidor registra rotas reais para criar chamada, trocar SDP WebRTC, aceitar, rejeitar, encerrar e listar histórico: `POST /api/sessions/{sid}/calls`, `POST /api/sessions/{sid}/calls/{id}/webrtc`, `POST /api/sessions/{sid}/calls/{id}/accept`, `POST /api/sessions/{sid}/calls/{id}/reject`, `DELETE /api/sessions/{sid}/calls/{id}` e `GET /api/events`.
- `POST /api/sessions/{sid}/calls` valida sessão pareada, telefone, concorrência por operador, limite por sessão, cria JID do peer, chama `sess.startOutgoing(...)`, grava status no broker e retorna `callId`.
- `Session.startOutgoing` gera `callID`, cria `CallManager` com `wa.NewSocket(s.client)` e chama `cm.StartCall(...)`.
- `CallManager.StartCall` monta chamada de saída, gera call key, inicializa RTP/codec, constrói `offer` com `signaling.BuildOfferStanza`, envia via `sock.Query`, processa ack e emite estado.
- Eventos reais de WhatsApp são tratados via `whatsmeow` em `Session.handleEvent`: `CallOffer`, `CallAccept`, `CallTransport`, `CallTerminate` e `CallReject` são roteados para o `CallManager` correto.
- Chamadas recebidas criam `CallManager`, fazem parsing da oferta e publicam evento/broker de inbound ringing.
- Aceitar/rejeitar/encerrar chama métodos reais do `CallManager`, que constroem e enviam stanzas de accept/reject/terminate.
- `/webrtc` cria uma bridge Pion WebRTC, recebe PCM do navegador e injeta em `CallManager.FeedCapturedPCM`; áudio remoto volta por `OnPeerAudio` para `Bridge.WritePCM`.
- O adaptador `internal/wa.Socket` usa `whatsmeow.DangerousInternals()` para `SendNode`, `WaitResponse`, `EncryptMessageForDevices`, `DecryptDM`, tokens de privacidade e resolução PN→LID.
- Há cleanup em troca de cliente, logout/delete/shutdown: `Session.replaceClient` e `Session.shutdown` chamam `teardownAllCalls`, encerrando chamadas e fechando bridges.

### No core-gateway-whatsapp, a validar no checkout correto

Com base nos exemplos do pedido, o que aparentemente já existe ou deve ser verificado:

- Feature flag `WHATSAPP_CALLS_ENABLED` ativa o módulo.
- Algum `CallManager` inicializa junto ao `WacSessionHandler`.
- `POST /calls/start` retorna `callId`.
- Logs `WHATSAPP_CALL_OUTGOING_BEGIN` e `WHATSAPP_CALL_OUTGOING_SENT` aparecem.
- Endpoints `/calls/webrtc`, `/calls/state` e `/calls/events` existem.

**Critério de “funciona de verdade”**: esses itens só contam como funcionais se, além do estado local, enviarem stanzas `<call>` reais pelo `whatsmeow.Client`/DangerousInternals, processarem eventos reais de chamada recebida e conectarem mídia/relay. Caso contrário, são scaffolding de API.

## 2. O que é apenas stub/esqueleto

### Sinais de stub no core-gateway-whatsapp

Classificar como stub/esqueleto se qualquer item abaixo for verdadeiro:

- `/calls/start` apenas cria UUID/callId, registra estado local ou emite log, mas não chama um builder de `<call>` offer e não executa `SendNode`/`Query` no socket WhatsApp.
- `/calls/webrtc` apenas aceita/retorna SDP mockado, sem `RTCPeerConnection`, ICE/DTLS/SCTP, DataChannel PCM e integração com encoder/decoder.
- `/calls/state` retorna estado interno sem ser derivado de eventos reais `CallOffer`, `CallAccept`, `CallTransport`, `CallTerminate`, `CallReject`.
- `/calls/events` publica SSE/WebSocket apenas com eventos locais e não com lifecycle real do WhatsApp.
- Não há `VoipSocket` ou equivalente que encapsule `whatsmeow.DangerousInternals`.
- Não há parsing/building real de stanzas `<call>`.
- Não há relay ack (`relaylatency`, endpoint relay, participant devices etc.).
- Não há call key criptografada por dispositivo e decrypt da call key em incoming calls.
- Não há STUN/SCTP relay.
- Não há RTP/SRTP.
- Não há codec MLow.
- Não há cleanup de goroutines, relay, SRTP, bridge e chamadas em disconnect/logout.

### Diferença crítica contra WaCalls

No WaCalls, `/calls` não é só API: ele aciona `CallManager.StartCall`, que monta offer, criptografa participantes, envia stanza e processa ack. `/webrtc` não é mock: cria `Bridge` Pion e conecta PCM ao core de mídia. Os eventos do `whatsmeow` são roteados para o `CallManager` real. Logo, qualquer core que pare em estado local/logs ainda não iniciou uma chamada WhatsApp real.

## 3. O que falta portar/adaptar do WaCalls

### CallManager real

- State machine completa: initiating/ringing/active/ended, transitions locais/remotas, timeout e cleanup.
- `StartCall`, `AcceptCall`, `RejectCall`, `EndCall` com stanzas reais.
- Handlers: `HandleCallOffer`, `HandleCallAccept`, `HandleCallTransport`, `HandleCallAck`, `HandleCallTerminate`.
- Callbacks para broker/eventos: `OnIncoming`, `OnStateChange`, `OnEnded`, `OnPeerAudio`.

### VoipSocket / integração whatsmeow

- Interface equivalente a `core.VoipSocket`.
- Adapter sobre `whatsmeow.Client` usando `DangerousInternals`.
- `SendNode`, `Query` com `WaitResponse`, `GetUSyncDevices`, `CreateParticipantNodes`, `DecryptCallKey`, `GetTCToken`, resolução PN→LID.

### Signaling build/parse

- Builders de offer, accept, reject, terminate, transport/preaccept.
- Parser robusto de `<call>` para call-id, creator, participants, relay endpoints, call key, ssrcs e reason.
- Compatibilidade com PN/LID/device JIDs.

### Relay ack

- Parser de ack de relay.
- Tratamento de endpoints, latência e fallback.
- Transição de estado com ack recebido.

### Call keys

- Geração de call key.
- Criptografia para devices via `EncryptMessageForDevices`.
- Decriptação em incoming offer via `DecryptDM`.
- Proibição de logar chaves.

### STUN

- Binding/atributos necessários para registrar/validar relay.
- Testes de pacote e parsing.

### SCTP relay

- Conexão Pion/SCTP usada pelo relay WhatsApp.
- DataChannel `wa-web-call`.
- Keepalive, callbacks de receive/connect e encerramento.

### SRTP/RTP

- Derivação de chaves por hop/call.
- Packetização RTP PT=120/16 kHz.
- Encrypt/decrypt SRTP.
- Jitter/ordering e tratamento de pacotes inválidos.

### MLow codec

- Encoder/decoder MLow puro Go ou binding seguro.
- Conversão PCM 16 kHz.
- Testes de roundtrip/vetores.

### WebRTC bridge

- Endpoint real de SDP offer/answer.
- `RTCPeerConnection`, ICE/DTLS/SCTP, DataChannel PCM.
- Ponte bidirecional browser PCM ⇄ CallManager ⇄ WhatsApp SRTP.

### Call registry

- Registro por call ID.
- Controle por sessão/WID/operador.
- Drain/cleanup em logout, disconnect, shutdown e troca de cliente.

### Session manager

- Uma instância isolada de registry/CallManager por sessão WhatsApp.
- Roteamento de eventos do `whatsmeow` para a chamada correta.
- Limites de chamadas concorrentes.

## 4. Mapa arquivo por arquivo

| WaCalls file | Função | Existe no core? | Adaptar? | Prioridade | Observações |
|---|---|---:|---:|---:|---|
| `cmd/server/bridge.go` | Bridge Pion WebRTC; SDP answer; DataChannel PCM; escreve PCM para browser | A validar | Sim | P1/Fase 3 | Necessário para `/calls/webrtc` real; sem ele endpoint é stub. |
| `cmd/server/broker.go` | SSE/event hub, registros de chamada, ownership por operador, histórico | A validar | Sim | P2/Fase 1/5 | Adaptar ao broker/Rabbit/eventos já existentes para não duplicar billing. |
| `cmd/server/callregistry.go` | Registry thread-safe callID → `CallManager` + `Bridge`; drain cleanup | A validar | Sim | P0/Fase 1 | Base para roteamento de eventos e cleanup. |
| `cmd/server/callrouting.go` | Extrai `call-id` de nodes `<call>` | A validar | Sim | P0/Fase 1 | Simples, mas crítico para eventos recebidos. |
| `cmd/server/httpapi.go` | Rotas HTTP de chamadas; start/webrtc/accept/reject/end/history/events | Parcial provável | Sim | P0/P1 | Mapear para `/calls/start`, `/calls/webrtc`, `/calls/state`, `/calls/events`. |
| `cmd/server/sessionmanager.go` | Cria/recupera sessões `whatsmeow`, lifecycle, logout/delete | Parcial provável | Sim | P0 | Integrar com `WacSessionHandler` sem quebrar sessões existentes. |
| `cmd/server/session.go` | Wiring principal: cria CallManager, roteia eventos `Call*`, cleanup | A validar | Sim | P0 | É o ponto mais importante para integrar com `whatsmeow.Client`. |
| `cmd/server/whatsapp.go` | Helper para embrulhar `events.Call*` em node `<call>` | A validar | Sim | P0 | Necessário porque eventos do whatsmeow trazem `Data` interno. |
| `internal/voip/call/callmanager.go` | Orquestra chamada, offer/accept/reject/end, callbacks, mídia | A validar | Sim | P0/P1 | Portar com adaptação a logs/contextos do core. |
| `internal/voip/call/callmanager_signaling.go` | Handlers de offer/accept/transport/ack/terminate | A validar | Sim | P0/P1 | Essencial para chamadas reais de entrada/saída. |
| `internal/voip/call/callmanager_relay.go` | Conexão e controle do relay | A validar | Sim | P1/Fase 2 | Bloqueia accepted/active estáveis. |
| `internal/voip/call/callmanager_media.go` | Encode/decode PCM↔MLow/RTP/SRTP | A validar | Sim | P2/Fase 4 | Alto risco CPU/goroutine. |
| `internal/voip/call/callmanager_srtp.go` | Inicialização e chaves SRTP | A validar | Sim | P2/Fase 4 | Não logar material criptográfico. |
| `internal/voip/call/callstate.go` | State machine e tipos de transição | A validar | Sim | P0/Fase 1 | Começar por aqui. |
| `internal/voip/call/helpers.go` | Helpers JID/SSRC/media | A validar | Sim | P1 | Portar com testes. |
| `internal/voip/core/types.go` | Tipos de domínio: state, direction, media, relay, reasons | A validar | Sim | P0 | Mapear aos DTOs existentes do core. |
| `internal/voip/core/voipsocket.go` | Interface de socket VoIP | A validar | Sim | P0 | Permite testar sem acoplar ao whatsmeow. |
| `internal/voip/media/encryption.go` | Derivação de chaves | A validar | Sim | P2/Fase 4 | Segurança crítica. |
| `internal/voip/media/srtp.go` | SRTP encrypt/decrypt | A validar | Sim | P2/Fase 4 | Necessário para áudio real. |
| `internal/voip/media/rtp.go` | RTP packetização/parsing | A validar | Sim | P2/Fase 4 | PT/clock conforme WhatsApp. |
| `internal/voip/media/pcm.go` | Conversão PCM | A validar | Sim | P2/Fase 3/4 | Ponte com browser. |
| `internal/voip/media/resample.go` | Resampling | A validar | Talvez | P3 | Depende do formato do áudio no core. |
| `internal/voip/media/ssrc.go` | Geração de SSRC | A validar | Sim | P1 | Compatibilidade por call/device. |
| `internal/voip/media/codec.go` | Interface codec | A validar | Sim | P2 | Abstração para MLow. |
| `internal/voip/media/mlow_codec_native.go` | Adapter do codec MLow | A validar | Sim | P2/Fase 4 | Sem MLow, não há áudio WhatsApp real. |
| `internal/voip/media/mlow/` | Codec MLow puro Go | Não provável | Sim | P2/Fase 4 | Grande volume; portar como pacote isolado. |
| `internal/voip/signaling/signaling_build.go` | Builders `<call>` | A validar | Sim | P0/Fase 1/2 | Núcleo para offer/accept/reject/hangup. |
| `internal/voip/signaling/signaling_parse.go` | Parser `<call>` | A validar | Sim | P0/Fase 1 | Núcleo para incoming e eventos. |
| `internal/voip/signaling/callkey.go` | Encode/decode da call key | A validar | Sim | P0/P1 | Segurança e interoperabilidade. |
| `internal/voip/signaling/relayack.go` | Parser relay ack | A validar | Sim | P1/Fase 2 | Necessário para saída real confiável. |
| `internal/voip/transport/stun.go` | STUN e parsing | A validar | Sim | P2/Fase 3/4 | Base de conectividade relay/ICE. |
| `internal/voip/transport/sctprelay.go` | SCTP relay/DataChannel WhatsApp | A validar | Sim | P2/Fase 3/4 | Alta complexidade. |
| `internal/voip/transport/subscriptions.go` | Subscriptions SSRC/relay | A validar | Sim | P2 | Necessário para receber mídia. |
| `internal/voip/wanode/jid.go` | Helpers JID | A validar | Sim | P0 | Evita erros PN/LID/device. |
| `internal/voip/wanode/nodeutil.go` | Helpers de attrs/children node | A validar | Sim | P0 | Reduz bugs de parsing/build. |
| `internal/wa/socket.go` | Adapter `VoipSocket` sobre `whatsmeow.Client` | A validar | Sim | P0 | Ponte indispensável com sessão real. |

## 5. Riscos

- **Quebrar mensagens normais:** uso de `DangerousInternals`, handlers e conexão podem interferir em envio/recebimento normal se compartilharem contexto, locks ou retries.
- **Interferir no billing:** eventos de chamada podem entrar no pipeline de mensagens/eventos e gerar cobrança indevida ou duplicada.
- **Interferir no Rabbit:** publicar estados de call no mesmo exchange/queue sem contrato pode quebrar consumers existentes ou aumentar volume.
- **Consumo de CPU por áudio:** MLow, SRTP e resampling são contínuos; várias chamadas por sessão podem saturar CPU.
- **Vazamento de goroutine:** relay, WebRTC, keepalive, SSE e timeouts precisam de cancelamento explícito.
- **Chamada presa:** estado local pode ficar ringing/active se `CallTerminate`/disconnect não for processado.
- **Reconexão WhatsApp:** após reconnect, CallManagers antigos devem ser encerrados; não reutilizar socket antigo.
- **Concorrência por WID:** múltiplos operadores tentando aceitar a mesma chamada precisam lock/claim atômico.
- **Logs sensíveis de SDP/SRTP:** SDP pode conter IPs/ICE; SRTP/call keys nunca devem ser logadas.
- **Compatibilidade PN/LID:** WhatsApp usa PN, LID e device JID; erro de resolução impede offer/accept.
- **Limites de sessão:** chamadas concorrentes precisam limite por WID/sessão para evitar banimento e exaustão.
- **Timeouts e backpressure:** áudio do browser sem relay conectado deve descartar ou bufferizar com limite.

## 6. Plano de implementação

### Fase 1 — portar protocolo base sem mídia real

Objetivo: deixar chamadas de entrada/saída controláveis no protocolo, ainda sem áudio bidirecional.

- Criar pacote de domínio `calls`/`voip` no core com `CallInfo`, estados, reasons e transitions.
- Portar/adaptar `callregistry` por sessão/WID.
- Criar interface `VoipSocket` e adapter para o `whatsmeow.Client` existente no `WacSessionHandler`.
- Portar `wanode` helpers e signaling parser/builder mínimo.
- Roteiar eventos reais `CallOffer`, `CallAccept`, `CallTransport`, `CallTerminate`, `CallReject` do `whatsmeow` para registry.
- Implementar accept/reject/hangup real com stanzas, sem mídia.
- Expor `/calls/state` e `/calls/events` a partir do estado real.
- Cleanup em disconnect/logout/reconnect.

### Fase 2 — chamada de saída real

Objetivo: `POST /calls/start` enviar offer real e receber ack/estado.

- Gerar call ID e call key.
- Resolver PN→LID e devices por USync.
- Criptografar call key para devices participantes.
- Montar `<call>` offer real.
- Enviar via `VoipSocket.Query` e processar ack.
- Portar relay ack.
- Estados `starting/ringing/accepted/ended` com timeout.
- Cleanup automático se offer falhar, expirar ou for rejeitado.

### Fase 3 — WebRTC bridge

Objetivo: endpoint `/calls/webrtc` estabelecer sessão de browser real e preparar canal PCM.

- Portar/adaptar `Bridge` com Pion.
- Criar `RTCPeerConnection`, SDP offer/answer, ICE/STUN e DataChannel PCM.
- Integrar bridge com `CallManager.FeedCapturedPCM` e `OnPeerAudio`.
- Adicionar limites de buffer e fechamento em ICE terminal.
- Sanitizar logs de SDP/ICE.

### Fase 4 — mídia WhatsApp

Objetivo: áudio bidirecional real.

- Portar RTP packetization/parsing.
- Portar SRTP e derivação de chaves.
- Portar SCTP relay e subscriptions.
- Portar codec MLow e testes de vetores.
- Conectar PCM browser → MLow → RTP → SRTP → relay.
- Conectar relay → SRTP decrypt → RTP → MLow decode → PCM browser.
- Implementar jitter, ordering, perda de pacote e keepalive.

### Fase 5 — produção

Objetivo: operar em ambiente multi-tenant sem afetar mensagens.

- Métricas: chamadas iniciadas, aceitas, rejeitadas, duração, falhas por fase, CPU, goroutines, jitter.
- Limites por WID/sessão/tenant/operador.
- Histórico persistente e auditável.
- Contratos de eventos no Rabbit/Webhook.
- Auditoria de segurança para logs, SDP, IPs e chaves.
- Painel/admin para chamadas ativas, encerramento forçado e troubleshooting.
- Testes de carga controlados.

## 7. Testes necessários

### Unitários

- Incoming `CallOffer` cria estado `ringing_in` e publica evento.
- `RejectCall` gera stanza real de reject com `call-id`/creator corretos.
- `AcceptCall` gera stanza real de accept e usa call key correta.
- `EndCall` gera stanza terminate real.
- `StartCall` monta offer real, resolve LID/devices e envia via `VoipSocket.Query`.
- Parser de `<call>` extrai `call-id`, creator, endpoints relay, participants e reason.
- Parser de relay ack cobre sucesso, ausência de endpoints e formato inválido.
- Call key encode/decode não vaza bytes em logs.
- State machine rejeita transições inválidas.
- Registry é thread-safe para add/get/remove/drain.
- Cleanup fecha bridge, relay, keepalive e remove registry.

### Integração

- Evento real `CallOffer` do `whatsmeow` cria chamada inbound e `/calls/events` entrega `ringing_in`.
- Reject envia stanza real ao WhatsApp e peer recebe rejeição.
- Accept envia stanza real e estado muda para accepted/active quando transport chega.
- Hangup envia terminate real e encerra no peer.
- Outgoing call envia offer real e peer toca.
- `/calls/webrtc` recebe SDP offer e retorna SDP answer válido.
- ICE/STUN conecta em browser moderno.
- SRTP não loga chave nem material derivado.
- Cleanup em disconnect/logout/reconnect encerra chamadas presas.
- Não afeta billing: eventos de call não criam cobrança/mensagem indevida.
- Não afeta passkey/autenticação: login/pareamento continuam estáveis.
- Não afeta envio normal: texto/mídia continuam funcionando sob chamada ativa.
- Rabbit/Webhook recebem eventos versionados e não quebram consumers.

## 8. Resultado final esperado

### Porcentagem estimada implementada hoje

- **WaCalls:** aproximadamente **90% a 100%** da pilha funcional de chamadas 1:1 de áudio, com ressalva de ser uma implementação não oficial e dependente de detalhes internos do WhatsApp Web/whatsmeow.
- **core-gateway-whatsapp:** sem checkout local, não há percentual auditável com evidência. Se o core contém apenas feature flag, rotas, estado local e logs citados, a estimativa é **10% a 20%** implementado.

### Porcentagem faltante

- Se o core ainda não possui signaling real, relay, SRTP/RTP, MLow e WebRTC bridge, faltam **80% a 90%**.

### Maior bloqueador técnico

O maior bloqueador é **integrar o protocolo `<call>` real do WhatsApp ao `whatsmeow.Client` existente sem quebrar mensagens normais**, incluindo call key por device, PN/LID, relay ack e roteamento correto dos eventos `Call*` por sessão/WID. A mídia (SRTP/RTP/MLow/SCTP) é a segunda maior complexidade, mas só deve ser atacada depois que o protocolo base estiver confiável.

### Primeira implementação recomendada

A primeira implementação recomendada é a **Fase 1**: portar/adaptar `core.VoipSocket`, `wanode`, `signaling` parser/builder, `callstate`, `callregistry` e wiring de eventos reais no `WacSessionHandler`, mantendo mídia desativada. Isso transforma o core de stub de API em uma base de protocolo verificável, com accept/reject/hangup reais e baixo risco relativo para mensagens existentes.

## Comandos usados na auditoria

- `pwd && find .. -name AGENTS.md -print`
- `find /workspace -maxdepth 2 -type d -name .git -printf '%h\n'`
- `rg --files`
- `git status --short`
- `find / -maxdepth 3 -type d -name 'core-gateway-whatsapp' 2>/dev/null | head`
- `rg -n "WacSessionHandler|WHATSAPP_CALLS|calls/start|calls/webrtc|calls/state|calls/events|CallManager|whatsmeow|relayack|VoipSocket|MLow|SRTP|SCTP|<call|call" -S . --glob '!client/node_modules'`
- `sed -n '1,320p' cmd/server/httpapi.go`
- `sed -n '1,320p' cmd/server/session.go`
- `sed -n '1,220p' internal/voip/call/callmanager.go`
- `sed -n '1,220p' internal/wa/socket.go`
- `sed -n '1,220p' internal/voip/core/voipsocket.go`
