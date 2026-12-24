# Station 7 – MQTT/MIX integration handoff
**Status: prepared, mock tested, NOT connected to MIX, any live broker, or a printer.**

The classroom broker URL/port, authentication, TLS trust configuration, Station 7 topic names, payload/schema, expected registration/check-ins and permissions must come from the instructor. The supplied message names and payloads are proposals, not the confirmed MIX contract. No address or credentials are embedded. MIX and Infoboard links are discovery references only: https://mix.trillo.ai and https://intellimake-infoboard.duckdns.org.

## Local verification
Install Node.js on the authorized computer. From this folder run `node test-agent.js` and `node test-mqtt-bridge.js` (no npm dependency needed for these tests). With the instructor's permission, install the MQTT.js dependency with `npm install` (requires package registry access). These tests use a mock EventEmitter client, not an MQTT server; actual dependency installation and wire tests are still pending.
Open **M4_Station7_Animated_Agent_Console.html** in Edge to demonstrate locally. The browser console and MQTT bridge are separate processes; the bridge uses the same agent engine but does not remotely synchronize the browser.

## Approved broker configuration (PowerShell, placeholders only)
Replace values with instructor-supplied details; never commit or share passwords, tokens or keys. Use the course-approved certificate/trust store.
```powershell
$env:M4_MQTT_URL = "mqtts://<approved-host>:<approved-port>"
$env:M4_TOPIC_BASE = "<approved-exact-station7-base>"
$env:M4_CLIENT_ID = "<approved-unique-client-id>"
$env:M4_OPERATOR = "<authorized-operator>"
# Set M4_MQTT_USER and M4_MQTT_PASSWORD locally using the course-approved private process.
# After authorization and schema mapping:
$env:M4_ENABLE_MQTT = "YES"
npm run bridge
```
The bridge rejects non-TLS external URLs; never disable certificate verification. Local loopback MQTT is allowed only for controlled testing. Use course ACLs so Station 7 may subscribe only to its designated request topic and publish only authorized outputs. MQTT.js docs: https://github.com/mqttjs/MQTT.js/blob/main/README.md.

## Proposed topic mapping
Append to the exact approved base: identity, status, task/request, task/decision, task/result, alert. Local approval is intentionally NOT subscribed to via MQTT; operator enters `approve TASK_ID` or `deny TASK_ID` locally. All outgoing payloads carry simulated:true. Incoming retained requests are ignored and outgoing messages are non-retained. Broker will emits offline/fault status on unexpected connection loss; schema must be approved. No arbitrary G-code or real printer commands exist. Initial connection and reconnect require deliberate reset, then a fresh request and approval. IDs are de-duplicated during a running process, not durable across restarts.

## Acceptance sequence (pending instructor)
1. Confirm credentials/ACLs, topic schema, registration and permitted simulation fallback.
2. On an authorized test namespace, connect and inspect identity/status messages; reset locally.
3. Publish missing, unknown and valid request; confirm NEED_INFO, REJECT, APPROVAL_REQUIRED; approve valid request locally.
4. Enter `run` four times (25 simulated layers per step), verify result SUCCESS and count=1.
5. Reset; submit new task; approve; run once; disconnect broker; confirm fault and frozen progress, then restore and reset without motion.
6. Archive broker receipts, timestamps, and screenshots with secrets redacted; instructor validates Infoboard/MIX receipt.
7. Do not connect real machine control unless authorized, repaired and separately validated; this adapter never executes physical commands.

## Known limits
No actual MQTT dependency install, wire broker handshake, schema validation, MIX registration, Infoboard telemetry, physical print, persistent duplicate ledger, or safety-rated controls verified. A local audit log is kept within the agent; broker outage delivery is not guaranteed. Before production, hardened authenticated operator identity, durable idempotency, timestamps, schema validation, safe state reconciliation and independent physical interlocks are needed.
