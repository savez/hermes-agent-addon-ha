# Changelog

## 0.12.0

**Hermes Agent v1.1.1** (da v1.0.5, commit `4f19896`). Plugin ufficiale
`homeassistant` riallineato allo SHA del catalogo di questo tag (`29d4315`,
versione 2.0.6, prima 2.0.5): con `HASS_ENTITY_ALLOWLIST` o
`HASS_ENTITY_DENYLIST` impostate controlla più modi di indicare un'entità.

Cosa cambia a monte per chi usa l'App (note complete nella
[v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)):

- **Suggerimento del prossimo messaggio** attivo di default: fa una richiesta
  in più al modello per ogni suggerimento. Si spegne con
  `display.prompt_suggestions: false`.
- **`/goal` arriva a 250 turni** (prima 20): per limitare la spesa c'è
  `goals.max_turns`.
- **Hermes può proporre cron** da approvare; `cron.proactive: false` li spegne.
- **skills.sh e ClawHub non sono più sorgenti di skill**: quelle già installate
  restano, senza aggiornamenti. Le skill revocate a monte non si caricano più.
- **I comandi del terminale non vedono più i segreti** di Hermes, dei plugin e
  degli header MCP; per i plugin c'è `terminal.env_passthrough`.
- **I messaggi vocali non usano più un'API a pagamento** solo perché la chiave
  c'è: per tenerla va impostato `stt.provider`.

Nessuna modifica a nginx, agli script dei servizi o a `render_config.py`.

- Controllati a monte, invariati: Python 3.14 e marker di `uv.lock`
  (`revision = 5`), uv 0.13.5, pnpm 12.15.0 (stessi sha256),
  `web/vite.config.ts`, `gateway_multiplex_mode.py`, `update_contract.py`,
  chiave di sessione e CSP della Webapp. Il nuovo controllo "richiesta locale
  diretta" di `web_server_boundary.py`, che esclude chi manda
  `X-Forwarded-Prefix` come nginx, riguarda solo due campi diagnostici dello
  stato.
- Verificato nell'immagine arm64 costruita in locale (builder `kiri`), avviata
  per intero con **s6 e bashio** contro un finto Supervisor che fa anche da
  proxy Ingress (`172.30.32.2`, prefisso `/api/hassio_ingress/...`):
  `hermes --version` dà v1.1.1 sul commit atteso; `/api/config` e
  `/api/sessions` 200 col token e 401 senza o con un token errato; `/api/ws`,
  `/api/pty` e il terminale (con ticket) si aprono; Chrome headless mostra la
  Webapp già autenticata dentro un iframe; SSH con chiave e `hermes --tui`
  partono; il token non compare nel log; con `ha_access: full` il plugin 2.0.6
  si carica e il toolset `homeassistant` è attivo, con `terminal`, `file` e
  `code_execution` spenti. Test del repo eseguiti nell'immagine, compresi
  quelli contro il resolver reale dei toolset: 51 passati.
- Il primo build si è fermato sul `git clone` con un HTTP 400 di GitHub; il
  secondo, identico, è riuscito. Se succede sul dispositivo, riprovare.
- **Non verificato:** Home Assistant reale (Ingress, MCP Server, API di Core),
  chat con un modello vero, Telegram e gli altri canali, l'aggiornamento di una
  `/data` esistente, il Pi, l'amd64.

## 0.11.1

Ripubblica la 0.11.0 con la correzione dell'iframe: sul dispositivo girava ancora
un `nginx.conf` senza la riscrittura di `frame-ancestors`, quindi Home Assistant
mostrava "non può aprire questa pagina". Nessun altro cambiamento.

## 0.11.0

**Il pannello è la Webapp di Hermes, non più la dashboard** (deprecata a monte
dalla v1.0.0: "slated for removal"). Stessa versione di Hermes della 0.10.0
(v1.0.5). Il gateway (`main-hermes`) serve la Webapp su `127.0.0.1:8788`
(`webapp.enabled`, `webapp.host`, `webapp.port` scritti da
`render_config.py`), la stessa porta della dashboard: nginx e il watchdog non
cambiano. Il servizio s6 `dashboard` non esiste più; nginx dipende da
`main-hermes`.

- **Build.** Il `Dockerfile` compila anche la Webapp
  (`apps/desktop/scripts/build-webapp.mjs`, in `apps/desktop/dist-webapp`)
  nello stesso `RUN` di pnpm. Il workspace privato `.build/` pesa ~1 GB e si
  cancella nello stesso `RUN`: nell'immagine di prova `/opt/hermes-agent` è
  1,1 GB (904 MB alla 0.9.0 senza Webapp). Sul Mac, in locale, la compilazione
  dura circa un minuto; sul Pi non l'ho misurata.
- **Token di sessione.** La Webapp, come la dashboard 1.0.x, non mette il token
  nella pagina e su loopback il suo browser entra solo con un link di lancio
  monouso stampato su un terminale. `main-hermes/run` genera il token (stabile
  se s6 riavvia solo il gateway), il gateway lo legge con
  `HERMES_DASHBOARD_SESSION_TOKEN=file:...`. nginx lo consegna al browser
  servendo `/hermes-ha-session.js`, che lo scrive nella `sessionStorage` della
  scheda alla chiave `hermes.webapp.session.v1:` + `[origin, base path]` (come
  fa la pagina di lancio), con un `<script src>` aggiunto in fondo al `<head>`
  da `sub_filter`. La 0.10.0 usava uno script inline: la Webapp risponde con
  una CSP (`script-src 'self'` più due hash) che lo blocca, e il browser
  mostrava "Sign in to Hermes". La CSP si tocca una sola volta, vedi sotto.
- **L'iframe di Home Assistant.** La Webapp manda `frame-ancestors 'none'` nella
  CSP, e il browser rifiutava il pannello ("Zen non può aprire questa pagina"
  nel browser dell'utente; riprodotto con Chrome headless in un iframe di
  prova, dove restava vuoto). nginx riscrive solo quella direttiva in
  `frame-ancestors 'self'` con un `map` su
  `$upstream_http_content_security_policy`; il resto della CSP resta quello del
  server. Con la riscrittura l'iframe di prova mostra la Webapp.
- Verificato nell'immagine arm64 costruita in locale (builder `kiri`), con il
  gateway come uid 1000 e nginx davanti: `/api/config` e `/api/sessions` 200
  col token e 401 senza; `/api/pty` e `/api/ws` si aprono con l'Origin di
  Home Assistant; il terminale (`/api/host-terminal`) si apre con un ticket
  monouso (`/api/webapp/socket-ticket`), come lo usa la Webapp; **Chrome headless** apre la Webapp già autenticata sia alla
  radice sia dietro un prefisso Ingress simulato (`/ing/`, `X-Ingress-Path`) e
  mostra la schermata di configurazione iniziale (home di prova vuota).
- **Non verificato:** gli script `run` sotto s6 e bashio (provata la stessa
  logica in `sh`); Home Assistant reale e l'iframe di Ingress; chat con un
  modello vero, il terminale nel browser (provato solo il WebSocket con
  ticket), `hermes --tui`; il Pi; l'amd64. Dopo il merge restano da rivedere in `DOCS.md` i molti
  riferimenti a "dashboard" (Channels, Update, terminale) contro la UI della
  Webapp, che è diversa. `web/` e la patch di Vite della dashboard sono ancora
  nel build ma non servono più: da togliere in una release successiva.

## 0.10.0

**Hermes Agent v1.0.5** (da v0.23.1, commit `e84079c`). Plugin ufficiale
`homeassistant` riallineato allo SHA del catalogo di questo tag (`a2cd37a`,
versione 2.0.5, prima 2.0.1).

**La dashboard non mette più il token di sessione nell'HTML, quindi l'App lo
inietta con nginx.** Dalla v1.0.0 la dashboard autonoma ha `html_token=False`:
il token arriva solo con un link di lancio monouso stampato su un terminale,
che sotto Ingress nessuno vede. Provato sull'immagine 1.0.5 senza correzione:
`/` risponde 200 ma `/api/config` e `/api/sessions` danno 401, il pannello
resterebbe vuoto. Ora `dashboard/run` genera un token a ogni avvio in
`/run/hermes-dashboard-token` (0600; stabile se s6 riavvia solo la
dashboard), la dashboard lo legge con `HERMES_DASHBOARD_SESSION_TOKEN=file:...`
e `nginx/run` lo mette in un include che `nginx.conf` inietta in testa
all'HTML con `sub_filter`. È un'eccezione dichiarata alla regola 6 del
`CLAUDE.md`; la barriera resta il login di Home Assistant (regole 5 e 7).

- Controllati a monte, invariati: Python 3.14, uv 0.13.5, pnpm 12.15.0 (stessi
  sha256), `uv.lock` `revision = 5`, ancora di `web/vite.config.ts` per la
  patch di Ingress, gestione di `X-Forwarded-Prefix`. Nuovo
  `hermes_cli/left_core_migration/` (prima un solo file): letto solo a
  campione.
- Verificato nell'immagine arm64 costruita in locale (builder `kiri`):
  `hermes --version` dà v1.0.5 sul commit atteso, il build verifica commit,
  pnpm e patch di Vite; con la dashboard come uid 1000 e nginx davanti
  (richieste con `X-Ingress-Path`, anche con `Accept-Encoding: gzip`)
  l'HTML contiene il token una volta sola e il prefisso giusto; `/api/config`
  e `/api/sessions` danno 200 col token e 401 senza o con un token errato;
  `/api/pty` e `/api/ws` si aprono con l'Origin di Home Assistant (la chat
  manda `gateway.ready`) e sono rifiutati senza token; il processo della
  dashboard non ha il token nell'ambiente.
- **Non verificato:** gli script `run` sotto s6 e bashio (provata in `sh` la
  stessa logica, non il servizio); un browser vero e `hermes --tui`; il Pi;
  l'amd64; le note di rilascio della 1.0 e `LEFT_CORE` oltre un controllo a
  campione. `docs/CHECKLIST-PI.md`, citato dal `CLAUDE.md`, non esiste nel
  repo.

## 0.9.0

**Hermes Agent v0.23.1** (da v0.22.5, commit `3b42157`, 7483 commit a monte,
con la v0.23.0 in mezzo). Plugin ufficiale `homeassistant` riallineato allo
SHA del catalogo di questo tag (`e7a218f`, sempre versione 2.0.1).

**Il frontend ora si costruisce con pnpm.** Dalla v0.23.0 il monorepo ha
lasciato npm: `package.json` non ha più `workspaces`, il `preinstall` esce con
errore se non c'è esattamente il pnpm di `pm/lock.json` e `engines.npm`
rifiuta npm. Il vecchio `npm install --workspace web --workspace ui-tui` del
`Dockerfile` si sarebbe fermato subito. Ora il `Dockerfile` scarica
`@pnpm/exe` 12.15.0 con sha256 fissato (arm64 e x64, come per himalaya) e
passa da `scripts/build/node-deps.mjs`, `web.mjs` e `tui.mjs` ufficiali. pnpm,
il suo store e i `node_modules` si cancellano nello stesso `RUN`: l'immagine
resta senza `node_modules`, `/opt/hermes-agent` è 904 MB (863 MB alla 0.8.6).

- Controllati a monte, invariati: uv 0.13.5, `uv.lock` `revision = 5` con
  marker `>=3.14` (come `PYTHON_VERSION`), ancora di `web/vite.config.ts` per
  la patch di Ingress, extra `all`, `anthropic`, `messaging`. Nuovi extra
  (`documents`, `documents-pdf`, `keychain`) non aggiunti: prima non c'erano.
- Nuova guardia a monte sull'Origin dei WebSocket (`web_server_boundary.py`):
  rifiuta un Origin loopback il cui host:porta differisce dall'header `Host`.
  Compatibile con nginx, che riscrive entrambi a `127.0.0.1:8788`.
- Verificato nell'immagine arm64 costruita in locale: `hermes --version` dà
  v0.23.1 sul commit atteso, il build verifica il commit, pnpm e il patch di
  Vite; la dashboard parte con `--skip-build` e risponde 200; `/api/pty` e
  `/api/ws` si aprono con Host e Origin come li scrive nginx (la chat manda
  `gateway.ready`) e rispondono 403 con un Origin estraneo; `hermes --tui` in
  un terminale entra nell'interfaccia; nessun "stale or missing" né "Cannot
  find module"; `/opt` resta di root. Test del progetto: 21 passati, 6
  saltati (i live, che richiedono un venv di Hermes).
- **Non verificato:** sul Pi, né l'amd64 (sha256 di pnpm per x64 copiato da
  `pm/lock.json`, build non provata); Ingress attraverso nginx e s6 non
  ripetuto (i WebSocket sono provati direttamente sulla dashboard); la parte
  di `left_core_migration.py` (808 righe cambiate) letta solo a campione.
  SQLite del Python gestito: 3.53.1, mentre l'immagine ufficiale ne compila
  una 3.53.4 per FTS5 trigram: nessun errore al build, ma la ricerca nelle
  sessioni non è stata provata.

## 0.8.6

**Immagine più leggera di ~440 MB: niente `node_modules`.** Servivano solo a
compilare il frontend della dashboard e la TUI. La TUI compilata
(`/opt/hermes-tui`) importa solo moduli interni di Node e il frontend è già
impacchettato in `web_dist`, quindi il `Dockerfile` li cancella nello stesso
`RUN` del build. `/opt/hermes-agent` passa da 1,3 GB a 863 MB, il layer di npm
da 528 a 104 MB. Il build sul Pi scrive meno sulla SD, e il backup automatico
prima di un aggiornamento esporta un'immagine più piccola.

- Vale solo perché la dashboard parte con `--skip-build`: senza, Hermes
  ricontrolla le dipendenze dei workspace e si torna al ciclo di riavvii del
  2026-10-12. È scritto nel `Dockerfile`, nello script del servizio e nella
  checklist di CLAUDE.md, da riverificare a ogni salto di versione.
- Verificato nell'immagine arm64 costruita in locale, con e senza
  `node_modules`, con risultati identici: la dashboard risponde 200, il
  terminale (`/api/pty`) mostra la TUI, la chat (`/api/ws`) invia
  `gateway.ready`, `hermes --tui` in un terminale vero parte
  nell'interfaccia interattiva, nessun "stale or missing" né "Cannot find
  module". Prova di Ingress attraverso nginx ripetuta; i 51 test passano.
  **Non verificato:** sul Pi.

## 0.8.5

**Hermes Agent v0.22.5** (da v0.22.2, commit `bf0203a`, 3291 commit a monte).
Le note di rilascio a monte sono quasi vuote (circa 700 PR rimandate alle note
della v0.23.0), quindi il controllo è stato fatto sul codice e dal vivo.

- **uv 0.11.6 → 0.13.5**, lo stesso che Hermes fissa in `pm/lock.json`: il
  suo `uv.lock` è passato a `revision = 5` ("uv resolution works again on
  newest uv"). I `resolution-markers` non cambiano, Python resta 3.14.
- **Plugin Home Assistant** allo SHA del catalogo `4d492b1` (sempre 2.0.1):
  filtri facoltativi sulle entità (`HASS_ENTITY_DENYLIST`,
  `HASS_ENTITY_ALLOWLIST`, `HASS_MAX_ENTITIES`), correzioni su aree ed errori
  di HA. I domini bloccati (`shell_command`, `command_line`, `python_script`,
  `pyscript`, `hassio`, `rest_command`) ci sono ancora.
- Usciti dal core verso il catalogo: langfuse, `hermes mcp serve`, il
  backend Singularity e `hermes import-agent`. Nessuno è usato in questa
  installazione (controllato sul Pi), quindi non entrano nell'immagine.
- Migrazione del config 50 → 51: toglie solo
  `cron.bot_chat_delivery_timeout_seconds`.
- Punti di contatto invariati o compatibili: `web/vite.config.ts` uguale (la
  patch di Ingress si applica), `update_contract.py` uguale, il
  `multiplex_profiles: true` esplicito vale ancora come decisione finale,
  `node-deps.mjs` aggiunge solo la preparazione di Electron per
  `apps/desktop`, che non installiamo.
- Verificato nell'immagine arm64 costruita in locale: build completo con
  tutti i suoi controlli (tag → commit, patch Vite, workspace `web` e
  `ui-tui`, TUI); `hermes --version` = v0.22.5 · stable;
  dashboard dietro il nginx dell'App con `X-Ingress-Path` come il
  Supervisor (prefisso iniettato, asset caricati, WebSocket `/api/pty` e
  `/api/ws` accettati, Origin estraneo rifiutato con 403,
  `can_update_hermes: false`); gateway avviato con copie dei `config.yaml`
  del Pi: multiplex su `default` e `savez`, config migrato a 51 con
  `auxiliary.vision`, `fallback_providers` e plugin intatti; plugin
  `image-render` funzionante con Pillow 13; i 51 test passano
  nell'immagine. **Non verificato:** sul Pi, con i bot Telegram veri.

## 0.8.4

**L'agente può trasformare SVG in PNG, JPG e WEBP.** Nuovo plugin dell'App
`image-render` (in `/opt/hermes-app-plugins`), con i tool `svg_to_image` e
`convert_image` nel toolset `image_render`. Serve a far disegnare all'agente
grafici e schemi in SVG e a mandarli come immagine (`MEDIA:<percorso>`).

- Nessuna dipendenza nuova in Python: usa `resvg_py` e Pillow, già nel venv di
  Hermes (`resvg_py` è nelle dipendenze base della v0.22.2 per le icone).
- **Font nell'immagine** (`fonts-dejavu-core`): il container non aveva
  nessun font, e resvg scarta in silenzio il testo che non sa disegnare —
  ogni grafico sarebbe uscito senza etichette. Verificato anche che una
  famiglia assente (es. "Comic Sans MS") fa sparire il testo pur con altri
  font installati: il plugin accoda `sans-serif` a ogni `font-family`.
- Funziona anche con `allow_shell_tools: false` e resta dentro la regola #8:
  scrive solo nella cache immagini del profilo con un nome generato, legge
  solo dalla cache, rifiuta nell'SVG ogni riferimento a file o URL esterni
  (un `<image href="/data/hermes/...">` verrebbe caricato da resvg), lato
  massimo 4096 px perché un `width="100000"` non uccida il gateway.
- `render_config.py` collega e abilita il plugin in ogni profilo a ogni
  avvio (`plugins.enabled`), salvo che l'utente l'abbia messo in
  `plugins.disabled`. Il collegamento del plugin HA è ora la stessa funzione.
- I `.pyc` dei plugin (`/opt/hermes-ha-plugins`, `/opt/hermes-app-plugins`)
  sono compilati al build come quelli di Hermes.
- Verificato nell'immagine arm64 costruita in locale: il loader di Hermes
  carica il plugin e registra i due tool; il resolver vero abilita
  `image_render` su `cli` e `telegram` con copie dei `config.yaml` del Pi
  (principale e `savez`); un SVG con testo accentato in una famiglia assente
  esce leggibile (controllato a occhio e sui pixel); riferimenti esterni e
  file fuori dalla cache sono rifiutati; il file prodotto sta in una
  cartella da cui il gateway consegna i `MEDIA:`. `test_toolsets_live.py`,
  `test_render_config.py` e `test_image_render.py` passano nell'immagine.
  **Non verificato:** l'invio reale su Telegram dal Pi, e il caso multiplex
  dentro il gateway (la prova ha usato un processo per profilo con
  `HERMES_HOME`): sul bot di `savez` il file dovrebbe finire in
  `profiles/savez/cache/images`.

## 0.8.3

**`himalaya` nell'immagine.** La skill `himalaya` di Hermes (e
`email-inbox-triage`, che la usa) richiede il comando `himalaya`, che non
c'era: sul Pi `which himalaya` non trovava nulla. Non si può installare a
runtime (regola #9), quindi il `Dockerfile` scarica il binario v1.2.0 con
checksum fissato, per aarch64 e amd64.

- Resta alla v1.2.0 di proposito: la v2 ha cambiato la CLI (`mailbox` al
  posto di `folder`, niente `template`) e la skill inclusa descrive la v1.
- Verificato: il binario statico (musl) parte sul Pi con lo stesso checksum
  del build, e lo stesso blocco del `Dockerfile` costruisce e stampa la
  versione in un container arm64 e amd64 puliti. **Non verificato:** il
  build completo dell'App e l'uso con una casella vera.
- Questa versione installa solo il programma: nessuna casella è
  configurata e non cambia nessuna impostazione. Per usarlo dall'agente
  serve il toolset `terminal` (`allow_shell_tools`), con il compromesso
  della regola #8.

## 0.8.2

**L'MCP di Home Assistant spento resta spento.**

- `render_config.py` a ogni avvio riscriveva per intero la voce
  `mcp_servers.homeassistant` (url e token), cancellando un `enabled: false`
  impostato dalla dashboard o a mano e qualunque altra chiave (filtri sui
  tool, header in più). Ora impone solo url e header `Authorization` e
  lascia il resto. Serve a chi con `full` vuole usare solo il plugin
  `homeassistant` senza i 27 tool MCP. Verificato con
  `test_mcp_user_keys_survive_restart`.

## 0.8.1

**Chat della dashboard e TUI di nuovo funzionanti; plugin Home Assistant
anche nei profili.** Correzioni dalla revisione finale della 0.8.0, che sul
Pi era già installata senza di esse.

- **La chat della dashboard e `hermes --tui` non potevano partire.** Senza
  un bundle pronto Hermes compila la TUI al primo uso dentro
  `/opt/hermes-agent/ui-tui/dist`, e con i lazy install spenti si fermava su
  `npm: not installed and lazy installs are disabled`. Sul Pi la TUI non
  risultava avviata dal 1° ottobre, quindi il problema c'era già con la
  0.7.x. Ora è compilata al build con `scripts/build/tui.mjs`, come
  nell'immagine ufficiale, in `/opt/hermes-tui`; `HERMES_TUI_DIR` e
  `HERMES_NODE` puntano lì e al node dell'immagine (anche per le sessioni
  SSH, tramite `/usr/local/bin/hermes`). Verificato nell'immagine di prova:
  `hermes --tui` in un terminale apre l'interfaccia.
- **Plugin HA anche nei profili.** Con `full` i profili
  (`profiles/*/config.yaml`) ricevono `HASS_TOKEN` ma non il plugin, e
  Hermes avvisava a ogni avvio che Home Assistant è uscito dal core. Ora
  `init-hermes.sh` chiama `render_config.py --profile`, che gestisce solo
  il plugin. Gli altri vincoli dell'App non sono ancora applicati ai
  profili: limite noto, da affrontare a parte.
- **Con `full`, `homeassistant` esce anche da `agent.disabled_toolsets` e da
  `plugins.disabled`.** Hermes applica quelle liste ai singoli tool e ai
  plugin: con la voce presente `full` resterebbe senza tool `ha_*`. Sul Pi
  non c'era (la riga letta in fase di analisi era in `skills.disabled`), ma
  una configurazione che la contiene non deve rompere `full`.

## 0.8.0

**Hermes Agent v0.22.2, fissato. L'update dalla dashboard è chiuso.
`ha_access: full` torna ad avere i tool di Home Assistant.**

- **Una versione dell'App = una versione di Hermes.** Il `Dockerfile` fissa
  `HERMES_REF=v0.22.2` e `HERMES_COMMIT=d923a5eb…`, e il build si ferma se il
  tag a monte non punta più a quel commit. Provato in locale con un commit
  sbagliato: `hermes-agent: v0.22.2 punta a d923a5eb…, atteso 0000…`.
  Perché: fino alla 0.7.x ogni build prendeva l'ultima release, ma il salto a
  v0.21.7 ha richiesto tre release di correzioni (0.7.2–0.7.4). Seguire in
  automatico l'ultima release non portava correzioni gratis, portava rotture
  non verificate.
- **Update in-place chiuso.** `/opt/hermes-agent/.install_method` = `docker`,
  il meccanismo che Hermes prevede per le immagini: `hermes update` rifiuta e
  la dashboard non offre più di applicare l'aggiornamento. `/opt` torna
  interamente di root, quindi l'eccezione della regola 4 sparisce. I `.pyc`
  sono compilati al build, perché a runtime Python non può più scriverli.
  Verificato nell'immagine di prova: `touch` come `hermes` → `Permission
  denied`; `hermes update` → rifiutato, commit invariato.
- **git e il checkout di root.** Con `/opt/hermes-agent` di root, git
  eseguito da `hermes` rifiutava il repository ("detected dubious ownership")
  e `hermes --version` diceva `vunknown`. Corretto con
  `safe.directory=/opt/hermes-agent` a livello di sistema; ora dice
  `v0.22.2`.
- **`ha_access: full` era rotto dalla 0.7.2.** Il toolset `homeassistant` è
  uscito dal core di Hermes nella v0.21.6 per diventare un plugin di
  catalogo, che Hermes installa al primo avvio solo con i lazy install
  attivi. Da noi sono spenti (regola 9), quindi con `full` l'agente non aveva
  nessun tool `ha_*`. Verificato sul Pi con v0.21.7 e un `HERMES_HOME`
  temporaneo: toolset `homeassistant` → nessun tool.
  - **Fix**: il plugin ufficiale (`hermes-official-plugins`, SHA
    `a4e311e4…` del catalogo, versione 2.0.1) è nell'immagine in
    `/opt/hermes-ha-plugins`, di root. `render_config.py` lo collega in
    `/data/hermes/plugins` e lo abilita solo con `full`, e lo scollega
    altrimenti. Nell'immagine di prova: con `full` sono attivi
    `ha_list_entities`, `ha_get_state`, `ha_list_services` e
    `ha_call_service`; con `mcp` nessuno.
  - `mcp` resta il default e non cambia: MCP e plugin non sono la stessa
    cosa (solo entità esposte ad Assist e solo intent, contro l'API REST
    completa).
- **Gateway unico per tutti i profili**: la logica di Hermes è invariata da
  v0.21.7 a v0.22.2. Il `multiplex_profiles: true` esplicito serve ancora,
  perché senza Hermes si rifiuterebbe ancora di multiplexare dentro un
  container s6.
- **Punti di contatto invariati** tra v0.21.7 e v0.22.2 (controllati sul
  codice): `web/vite.config.ts`, workspace ed `engines` npm, extra Python,
  `requires-python` e marker di `uv.lock` (Python 3.14), `node-deps.mjs`,
  `pm/lock.json`.
- **Verificato sul Pi** (2026-10-21, via SSH): Hermes v0.22.2 al commit
  atteso, `hermes --version` corretto; `/opt/hermes-agent` di root e
  `hermes update` rifiutato; gateway e dashboard su (HTTP 200), multiplex e
  cron sui due profili; MCP con 27 tool. Con `ha_access: full` sul profilo
  principale i quattro tool `ha_*` sono attivi, con `HASS_TOKEN` letto da
  `.env` (tolto apposta dall'ambiente del processo di prova).
- **Rimasto aperto, corretto nella 0.8.1**: TUI e chat della dashboard,
  plugin HA nei profili.

## 0.7.4

**La dashboard ricostruiva il frontend a ogni avvio e falliva in ciclo:
`--skip-build`.**
Terza e ultima conseguenza del salto a hermes-agent v0.21.7. La 0.7.3 aveva
aggiunto il workspace `ui-tui` — necessario, ma **non era quello il
problema**.

- **Causa vera**: `scripts/build/node-deps.mjs` non guarda se i
  `node_modules` ci sono. Calcola una **ricevuta**, un hash che include
  `process.versions.node`, la versione di npm, la piattaforma, gli argomenti
  e i checksum di `package-lock.json` e di ogni `package.json`, e la confronta
  con quella scritta da un'installazione precedente. Due motivi per cui non
  può mai combaciare nel nostro caso: il nostro `npm install` non scrive
  nessuna ricevuta, e soprattutto **le versioni non coincidono** — misurato
  sul dispositivo: immagine `node 26.11.1 / npm 11.20.0`, runtime
  `node 26.7.0 / npm 12.0.2`, perché il package manager di Hermes si scarica
  una toolchain fissata in `pm/lock.json` dentro `$HERMES_HOME/tools`.
- **Fix**: `--skip-build` nel servizio s6 della dashboard — *"Skip the web UI
  build step and serve the existing dist"*. Il frontend è già compilato
  nell'immagine e il `Dockerfile` lo verifica. Provato sul dispositivo prima
  di scriverlo: `HTTP 200`, log
  `→ Skipping web UI build (--skip-build); using dist at .../web_dist`.
- **Non è un ripiego**: per un'immagine immutabile, ricostruire il frontend a
  ogni avvio non ha senso. Lo si faceva solo perché prima non falliva.
- Il workspace `ui-tui` introdotto nella 0.7.3 **resta**: serve alla TUI
  raggiungibile via SSH, che gira davvero (`node .../ui-tui/dist/...`).


## 0.7.3

**La dashboard non partiva più: dalla v0.21.7 servono due workspace Node, non
uno.**
Il build della 0.7.2 è riuscito e ha portato Hermes Agent a **v0.21.7**. Poi
il servizio della dashboard è entrato in ciclo di riavvii.

- **Errore**, ripetuto a ogni tentativo:
  `Workspace dependencies are stale or missing and lazy installs are disabled`
  da `scripts/build/node-deps.mjs`, invocato con
  `--workspace ui-tui --workspace web`.
- **Causa**: il `Dockerfile` installava `npm install --workspace web`. Nella
  v0.21.7 la dashboard, prima di avviarsi, verifica **entrambi** i workspace.
  Verificato nell'immagine costruita: `node_modules` presenti nella radice
  (305 pacchetti) e in `web` (4), **assenti in `ui-tui`**. Con i lazy install
  spenti (regola #9) non può rimediare da sé, quindi s6 riavvia il servizio
  all'infinito.
- **Fix**: `--workspace ui-tui` aggiunto all'install, e un
  `test -d ui-tui/node_modules` accanto ai controlli che già verificano
  `web_dist/index.html` e la patch del base path. Senza quel controllo
  l'immagine si costruisce e consegna il ciclo di riavvii.

**Nota sul provider di memoria `holographic`.** La v0.21.7 lo ha **rimosso**
dai provider inclusi (restano `retaindb` e `byterover`) e non è nel catalogo
dei plugin. Non va reinserito nell'immagine: Hermes carica i plugin anche da
`$HERMES_HOME/plugins`, quindi la sede giusta è
`/data/hermes/plugins/memory/holographic` — nel volume persistente, fuori dal
clone git, immune a rebuild e `hermes update`. Si recupera dal tag precedente
senza sporcare l'indice git:

```sh
git -C /opt/hermes-agent fetch origin tag v2026.9.24 --no-tags
git -C /opt/hermes-agent archive v2026.9.24 plugins/memory/holographic \
    | tar -x -C /tmp
cp -r /tmp/plugins/memory/holographic /data/hermes/plugins/memory/
```

Verificato sul dispositivo: il plugin implementa l'interfaccia
`MemoryProvider` della v0.21.7 **senza metodi mancanti**, si carica per tutti
i profili, e il recupero vettoriale resta attivo (`HRR = 0.3`, grazie a numpy
nell'immagine dalla 0.6.4).


## 0.7.2

**`render_config.py` prendeva in prestito PyYAML da hermes-agent, e upstream
è passato a `ruamel.yaml`.**
Seconda cosa emersa costruendo davvero la v0.21.7, dopo il salto a Python
3.14 della 0.7.1.

- **Errore**: il build si ferma su
  `ModuleNotFoundError: No module named 'yaml'`, al controllo di import.
  Fra i 119 pacchetti installati da `uv sync` c'è `ruamel-yaml==0.18.16`;
  `pyyaml` non c'è più.
- **Causa**: `render_config.py` fa `import yaml` e gira con il venv di
  hermes-agent (`init-hermes.sh`: `PY=/opt/hermes-agent/.venv/bin/python`).
  Quel modulo non è mai stato una nostra dipendenza **dichiarata**: arrivava
  come transitiva di hermes-agent, e ha smesso di arrivare. È l'unica
  dipendenza esterna di quello script — gli altri import sono `hashlib`,
  `os`, `sys`.
- **Fix**: `pyyaml` installato esplicitamente accanto a `numpy`. La
  dipendenza è nostra e ora è dichiarata come tale.
- **Cosa ci ha salvato**: il controllo
  `.venv/bin/python -c "import yaml, ..."` — già presente da prima, esteso a
  `numpy` nella 0.6.4 — ha **fermato il build** invece di consegnare
  un'immagine che si costruisce e poi **non parte**, dato che
  `init-hermes.sh` esegue `render_config.py` a ogni avvio. Senza, l'add-on
  sarebbe morto all'avvio con un errore che non rimanda a questa causa.


## 0.7.1

**Il build della 0.7.0 falliva: Hermes v0.21.7 vuole Python 3.14.**
La correzione del tag introdotta nella 0.7.0 ha funzionato — il clone è
passato a `v0.21.7` — e ha fatto emergere un secondo problema che prima
restava nascosto dietro la versione vecchia.

- **Errore**: `uv sync --frozen` muore con
  `The current Python platform is not compatible with the lockfile's
  supported environments: python_full_version >= '3.14'`.
- **Causa**: il `Dockerfile` fissava `PYTHON_VERSION=3.12`. Il `pyproject`
  della v0.21.7 dichiara `requires-python = ">=3.11, <3.15"`, quindi la 3.12
  *sarebbe* ammessa — ma `uv.lock` è stato risolto per la sola 3.14
  (`resolution-markers = ["python_full_version >= '3.14' ..."]`), e `--frozen`
  pretende l'ambiente del lock, non uno qualsiasi fra quelli ammessi. È la
  distinzione che ha fatto perdere tempo: `requires-python` e gli ambienti
  del lock sono due vincoli diversi.
- **Fix**: `PYTHON_VERSION=3.14`. Verificato che la build standalone
  `cpython-3.14.8` per `aarch64-unknown-linux-gnu` esista e sia installabile
  da uv. Nessun altro punto del repo fissa una versione di Python: il
  percorso di `site-packages` non è mai scritto a mano.
- **Nota**: questo vincolo va ricontrollato a ogni salto di versione di
  hermes-agent, perché dipende da come upstream rigenera il lock. Il commento
  nel `Dockerfile` lo dice accanto all'`ARG`.


## 0.7.0

**Il build era fermo su `v0.21.5` e avrebbe continuato per sempre: upstream
ha cambiato schema di tag.**
Hermes è passato dai tag a data (`v2026.9.24`) al semver (`v0.21.7`). Il
`Dockerfile` risolveva "l'ultimo tag" con `git ls-remote --sort=-v:refname`,
che ordina **per versione**: `2026` batte `0`, quindi i vecchi tag a data
avrebbero vinto per sempre.

- **Sintomo**: nessuno. Ogni rebuild reinstallava `v2026.9.24` — cioè
  `v0.21.5` — stampando "ultimo tag risolto al build" come se fosse giusto.
  L'add-on sarebbe rimasto indietro in silenzio a ogni aggiornamento futuro.
- **Verifica**: `git ls-remote --tags --sort=-v:refname` sul repo di Hermes
  restituisce oggi, in testa, `v2026.9.24 · v2026.9.21 · v2026.9.14`. La
  release corrente è `v0.21.7`.
- **Fix**: la fonte autorevole è l'**API delle release** di GitHub, che
  restituisce esattamente "l'ultimo tag di release" come vuole la regola #2.
  Resta un fallback sui tag git per quando l'API non risponde (limite non
  autenticato: 60 richieste/ora per IP), che filtra i soli tag semver
  escludendo quelli con un anno a quattro cifre. Entrambi i percorsi
  verificati: danno `v0.21.7`, e il fallback non fa abortire il build.
  Aggiunto `curl` allo stage builder — che non finisce nell'immagine finale,
  ricostruita da zero nello stage 2.
- **Conseguenza**: questa versione porta Hermes Agent da **v0.21.5 a
  v0.21.7**.

**Nota sull'aggiornamento.** Niente di tuo viene perso: memoria
(`memories/`, `memory_store.db`), skill, cron, `config.yaml`, `.env`,
`SOUL.md` e sessioni stanno in `/data/hermes`, che il rebuild non tocca.
Viene ricostruito solo `/opt/hermes-agent`.


## 0.6.4

**La memoria `holographic` aveva la ricerca vettoriale spenta, in silenzio.**
Il provider di memoria `holographic` — SQLite locale, nessuna dipendenza,
l'unico degli otto che non manda nulla fuori — dichiara NumPy come
*opzionale*. Senza, non fallisce: **degrada**.

- **Causa**: `FactRetriever.__init__`
  (`plugins/memory/holographic/retrieval.py`) controlla `hrr._HAS_NUMPY` e,
  se è falso, ridistribuisce i pesi da `fts=0.4 / jaccard=0.3 / HRR=0.3` a
  `fts=0.6 / jaccard=0.4 / **HRR=0.0**`. Le azioni `probe`, `related` e
  `reason` di `fact_store` ricadono su FTS5 (`"Falls back to FTS5 without
  numpy"`). Nessun log, nessun avviso: la memoria funziona, ma solo per
  parole che combaciano. Misurato sul Pi: `_HAS_NUMPY: False`, `HRR = 0.0`.
- **Perché non si risolve a runtime**: installare NumPy nel venv a mano
  regge fino al primo `hermes update`, che esegue `uv sync` — e il sorgente
  di Hermes lo dice esplicitamente: *"`uv sync`/reinstall strips anything
  Hermes' own lock does not know"*. Sarebbe sparito senza dire niente,
  riportando la memoria alla sola ricerca testuale.
- **Fix**: `uv pip install numpy` nel venv dell'agent in fase di build, con
  `numpy` aggiunto al controllo di import che già verifica `yaml`,
  `cryptography`, `fastapi`, `uvicorn` — così un'immagine che lo perde
  **non si costruisce** invece di costruirsi monca. Costo: 68 MB
  (40 `numpy` + 28 `numpy.libs`, misurati su aarch64).
- **Nota per chi aggiorna**: i fatti salvati *prima* di questa versione non
  hanno il vettore HRR (colonna `hrr_vector` vuota) e restano invisibili
  alla ricerca vettoriale finché non vengono riscritti. Si ricalcolano
  chiamando `MemoryStore._compute_hrr_vector(fact_id, content)` sulle righe
  con `hrr_vector IS NULL`.


## 0.6.3

**Il pulsante "Update" ora segue le release, non il branch `main`.**
Incidente reale sul Pi il 2026-09-29: premuto Update, l'assistente non è
più partito con
`cannot import name 'TODO_LEGACY_ALIASES' from 'tools.todo_tool'`.

- **Causa**: per un'installazione da **sorgente** — la nostra: `git clone`,
  nessuno stamp di pacchetto — il canale predefinito di Hermes è `main`, non
  `stable` (`hermes_cli/update_channel.py`, `default_channel`: *"«self»
  source installs follow main"*). Il pulsante ha quindi portato il checkout
  dal tag `v2026.9.24` a `main`, **2129 commit dopo l'ultimo tag canary**,
  cioè sviluppo non rilasciato. Conseguenze a cascata: l'`ImportError`
  sopra, e la nostra patch a `vite.config.ts` messa in autostash e **non
  ripristinata** per conflitto (lo scenario già documentato in `DOCS.md`
  come rischio residuo della 0.5.2) — quindi anche le pagine System/Chat
  sarebbero tornate bianche al primo rebuild del frontend.
- **Fix**: `render_config.py` scrive sempre il canale `stable` nel record
  per-installazione (`update.installs.<id>.channel`), dove `<id>` è
  `sha256(percorso di installazione)[:16]` — verificato che per
  `/opt/hermes-agent` dà `ffad2f5543956651`, lo stesso id che genera
  `hermes update --set-channel stable`. Scelta confermata dall'utente:
  restare sempre su `stable`.
- **Da sapere**: il rimedio a un Update finito su `main` è **ricostruire
  l'App**. Il build riclona l'ultimo tag di release e riapplica da solo la
  patch a `vite.config.ts`, senza toccare `/data/hermes` (profili, memoria,
  cron restano). Verificato che l'incidente aveva toccato solo cache
  rigenerabili: `_config_version` era rimasto a 46.

## 0.6.2

**I profili secondari ora vengono davvero serviti dal gateway.** Trovato dal
messaggio che Hermes stesso mostrava sul Pi il 2026-09-28 (T8):

```
Your gateway serves only one profile. Not served: ivana, savez.
Why: s6-supervised container without a root gateway slot
     (/run/service/gateway-default); the container's boot registers it.
```

- **Causa**: Hermes multiplexa i profili solo dopo un controllo preliminare
  che **si rifiuta** quando gira sotto s6 e non trova lo slot dinamico
  `/run/service/gateway-default` — quello che l'immagine ufficiale registra
  al boot. Da noi quello slot non esiste di proposito: il gateway è il
  servizio s6 **statico** `main-hermes` (0.6.0), scelto per non rendere
  `/run/service` scrivibile da `hermes`. Per Hermes è quindi un falso
  positivo, e il risultato era un gateway che serviva solo `default`.
- **Fix**: `render_config.py` ora scrive sempre
  `gateway.multiplex_profiles: true`. Un `true` esplicito **salta** quel
  controllo (`hermes_cli/gateway_multiplex_mode.py`, `resolve_multiplex_mode`:
  `if current: return MultiplexDecision(True, "config")`), ed è corretto
  affermarlo perché l'architettura dell'App garantisce esattamente **un**
  gateway: s6 ne supervisiona uno solo e la registrazione dinamica
  per-profilo non è raggiungibile.
- **Verificato in produzione**: prima `served_profiles()` restituiva solo
  `('default',)`; applicata la chiave e riavviato il gateway, restituisce
  `('default', 'ivana', 'savez')`. Verificato anche che `render_config.py`
  conserva tutte le chiavi che non gestisce (modello, dashboard, platforms,
  moa) mentre aggiunge la nuova.

## 0.6.1

**Il token di Home Assistant ora viene propagato ai profili secondari.**
Trovato creando i primi profili aggiuntivi sul Pi reale il 2026-09-28 (T8):

- `init-hermes.sh` riscriveva `HERMES_HA_TOKEN` solo in
  `/data/hermes/.env`. Ma il token del Supervisor **cambia a ogni avvio del
  container**, e ogni profilo creato con `hermes profile create` ha un
  proprio `.env` più un `config.yaml` che punta allo stesso MCP di HA con
  `${HERMES_HA_TOKEN}`. Risultato: un profilo secondario si portava dietro
  la copia del token presa al momento della clonazione e **perdeva
  l'accesso a Home Assistant al primo riavvio dell'App** (l'MCP avrebbe
  risposto 401 senza che niente lo spiegasse).
- Ora lo script scrive il token in tutti i profili sotto
  `/data/hermes/profiles/`, saltando le cartelle nascoste (es. il
  tombstone `.deleted`), e lo segnala nel log: *"Token di HA propagato a N
  profilo/i secondario/i"*. Le altre chiavi dei `.env` — API key dei
  provider e i token dei bot di ciascun profilo — restano intatte.
  Verificato con un test della logica su Linux (stessa `sed` della
  produzione): token aggiornato ovunque, tutto il resto preservato.

## 0.6.0

**Il gateway (Telegram e gli altri canali) ora parte davvero.** Tre problemi
distinti, tutti diagnosticati collegandosi via SSH al Pi reale il 2026-09-26
(T7) — non per ipotesi:

- **Il gateway non partiva affatto**: `hermes gateway run` non gira in
  foreground come sembra, ma rimbalza su `gateway start`, che prova a
  registrarsi come servizio s6 *dinamico* scrivendo in `/run/service` — di
  root, non scrivibile dall'utente `hermes` — e muore con
  `[Errno 13] Permission denied: '/run/service/.gateway-default.tmp'`.
  Quella registrazione dinamica assume per giunta i path dell'immagine
  ufficiale (`/opt/hermes/.venv`, `/opt/data`), che qui non esistono: anche
  con i permessi aperti avrebbe generato un servizio morto all'avvio.
  **Fix**: nuovo servizio s6 *statico* nostro,
  `rootfs/etc/s6-overlay/s6-rc.d/main-hermes/`, che esegue
  `hermes gateway run --replace` come utente `hermes` con
  `HERMES_S6_SUPERVISED_CHILD=1` (il sentinella che disattiva il rimbalzo su
  `gateway start`). Il nome `main-hermes` è quello che hermes-agent si
  aspetta per il servizio statico del gateway, così `hermes doctor` lo
  riconosce. Verificato dal vivo: con quel sentinella il gateway si avvia
  e resta su.
- **Telegram non si attivava comunque**: `ModuleNotFoundError: No module
  named 'telegram'` → `Platform 'Telegram' requirements not met` / `No
  adapter available for telegram`. L'extra `messaging`
  (`python-telegram-bot`, discord, slack) è stato tolto da `all` upstream il
  2026-05-12 perché conta di installarsi pigramente al primo uso — e noi i
  lazy install li abbiamo disattivati (regola #9). **Fix**: aggiunto
  `--extra messaging` a `HERMES_EXTRAS` nel Dockerfile, che è esattamente la
  via d'uscita prevista dalla regola #9 (nuovi provider = extra + rebuild).
- **`git` non era nell'immagine finale**: era installato solo nello stage di
  build. Quindi il pulsante "Update" della dashboard (regola #1, abilitato
  di proposito) era semplicemente **impossibile**, e con lui l'autostash che
  porta avanti la patch a `vite.config.ts` introdotta in 0.5.2. **Fix**:
  `git` aggiunto anche allo stage runtime.

## 0.5.3

**Fix per "sidecar connect failed" / "Reconnect side panel" e per il
terminale (pty) di Chat/System sotto Ingress**, trovato da un caso reale
sul Pi (log `pty refused: origin_mismatch origin=http://<ip-di-home-assistant>:8123
bound=127.0.0.1 peer=127.0.0.1`) e verificato con test diretti sul codice
e con un handshake WebSocket reale:

- **Causa**: tutte le rotte WebSocket della dashboard (`/api/pty` — il
  terminale usato anche dalla Chat principale, `/api/ws` — il sidecar
  JSON-RPC del pannello laterale, `/api/events` — il feed di attività)
  ripetono un controllo anti-DNS-rebinding sull'header `Origin`,
  indipendente da quello sull'Host già corretto in `0.3.4` (il middleware
  HTTP normale non gira sulle rotte WebSocket, quindi hermes-agent lo
  ripete lì). Il browser manda l'Origin reale
  (`http://<ip-di-home-assistant>:8123`), che non combacia con l'interfaccia di
  bind (`127.0.0.1`) — connessione rifiutata (403 all'handshake).
- **Fix**: aggiunto in `nginx.conf`, accanto all'override esistente di
  `Host`, `proxy_set_header Origin http://127.0.0.1:8788;` — stesso
  principio del fix già in produzione per l'Host.
- **Verificato**: build reale, poi con un client WebSocket vero
  (`websockets`) e un token di sessione valido, stessa richiesta a
  `/api/pty`: **rifiutata (403)** con l'Origin reale del browser,
  **accettata** con l'Origin riscritto come fa ora `nginx.conf`.

## 0.5.2

**Fix reale (non più "al buio") per System/Chat che restavano vuote sotto
Ingress**, trovato leggendo il codice sorgente di Vite/hermes-agent e
verificato con una build e un'esecuzione reali (non solo sul Pi):

- **Causa**: `hermes-agent` riscrive correttamente il prefisso di Ingress
  in `index.html` a ogni richiesta (per questo il caricamento iniziale
  funzionava), ma non nei file `.js` già compilati delle pagine caricate
  "on demand" (React.lazy). Vite/Rolldown vi fissa in fase di build il
  percorso assoluto `/assets/...` come stringa fissa, indipendente da
  qualunque header. Aprendo System (che carica anche il CSS del terminale
  xterm) il browser tentava di scaricare quei file **direttamente da Home
  Assistant Core** (`<ip-di-home-assistant>:8123/assets/...`), non dal nostro
  addon — 404 sicuro. Il fallimento del preload del CSS interrompeva tutto
  il caricamento della pagina, che per questo restava vuota.
- **Fix**: `patches/vite-base-path-runtime.snippet`, applicato con `sed`
  nel Dockerfile su `web/vite.config.ts` prima della build del frontend.
  Aggiunge un `experimental.renderBuiltUrl` che calcola quell'URL **a
  runtime nel browser** usando `window.__HERMES_BASE_PATH__` — variabile
  che il backend di hermes-agent inietta già correttamente a ogni
  richiesta (la stessa che usa per il router della SPA). Verificato: build
  reale, poi container reale in esecuzione, curl con `X-Ingress-Path`
  simulato — il bundle compilato usa `(window.__HERMES_BASE_PATH__||"")+`
  al posto della stringa fissa, e `window.__HERMES_BASE_PATH__` viene
  impostato al prefisso corretto prima che il modulo JS lo legga.
- **Applicata senza commit git, deliberatamente**: `hermes update` fa
  autostash di ogni modifica non committata prima del `git pull` e la
  riapplica dopo (comportamento nativo di hermes-agent, non nostro — vedi
  `hermes_cli/update_cmd_stash.py` upstream), quindi questa patch
  sopravvive agli aggiornamenti dalla dashboard senza bisogno di un
  rebuild Docker completo. Unico rischio residuo, non distruttivo: se una
  futura release upstream modificasse proprio quelle righe di
  `vite.config.ts`, l'autostash potrebbe andare in conflitto — in quel
  caso `hermes update` lascia la patch (non il resto dell'aggiornamento)
  parcheggiata nello stash e il codice si aggiorna comunque; la patch va
  poi ripristinata con un rebuild Docker.
- Confermato inerte (non l'ipotesi giusta) il fix "al buio" per il
  prefisso del path aggiunto in 0.5.0 (T6bis): l'`access_log` dedicato
  mostra `request_uri`/`rewritten_uri` sempre identici sul Pi reale — il
  Supervisor toglie già da solo il prefisso del token. Lasciato in
  `nginx.conf` perché innocuo.

## 0.5.1

Richiesta esplicita dell'utente: l'immagine occupava quasi 3GB.

- **Riduzione dimensione immagine**: il `git clone` di `hermes-agent` nel
  Dockerfile ora usa `--filter=tree:0` invece di un clone completo. Scarica
  comunque TUTTA la storia dei commit (nessun impatto sulla sicurezza di
  `hermes update`, che fa `git fetch`/`git merge --ff-only` dopo il primo
  avvio — verificato empiricamente: un `git fetch` su un repo clonato così
  funziona normalmente), ma non gli alberi/blob delle versioni passate dei
  file, che restano scaricabili al bisogno. Su questo repo taglia `.git` da
  ~1.1GB a ~130MB (circa 900MB in meno). Scartata l'alternativa
  `--depth 1` (clone superficiale): taglia anche la storia dei commit,
  rendendo i `git fetch` futuri di `hermes update` meno affidabili o a
  rischio di fallire.

## 0.5.0

Tornati a Ingress dopo meno di un giorno sulla porta diretta (0.4.0):
un profilo Hermes potrebbe in futuro legarsi a un'utenza HA, il che
richiede l'identità che passa da Ingress — vedi `CLAUDE.md` regola #5.

- Ripristinati `ingress`/`ingress_port`/`panel_*` in `config.yaml`, la
  allow-list nginx limitata al Supervisor, l'override `Host`, la
  traduzione `X-Ingress-Path` → `X-Forwarded-Prefix`.
- **Fix "al buio" (T6bis), non ancora confermato sul Pi**: aggiunta a
  `nginx.conf` una riscrittura del path (`rewrite ... last;` a livello di
  server) che toglie il prefisso `/api/hassio_ingress/<token>` dal path
  della richiesta **se il Supervisor non lo toglie già da solo** — ipotesi
  per spiegare perché System/Chat non si caricavano anche con il fix
  dell'header già applicato in 0.3.2. Se il Supervisor lo toglie già, il
  fix non ha alcun effetto (verificato in entrambi gli scenari
  localmente). Aggiunto un `access_log` dedicato (`ingress_debug`) che
  mostra `request_uri` (come arrivato) vs `rewritten_uri` (dopo il fix)
  per ogni richiesta — usalo per confermare quale caso si applica
  davvero e se System/Chat ora funzionano.
- SSH (porta 2222) pubblicata direttamente sulla LAN per default (decisione
  indipendente da quella sopra, presa nello stesso momento): niente più
  tunnel obbligatorio via "Advanced SSH & Web Terminal" per la CLI.

## 0.4.0

Scelta esplicita dell'utente, dopo una serie di bug del prefisso di
Ingress mai completamente risolti (0.3.2/0.3.3/0.3.4) — vedi `CLAUDE.md`
regola #5 e `DOCS.md` → "Modello di sicurezza":

- **Rimosso il pannello Ingress**: niente più `ingress`/`ingress_port`/
  `panel_*` in `config.yaml`. La dashboard è ora raggiungibile
  **direttamente sulla LAN**, porta **8099** (pubblicata di default),
  come un'App con una sua porta pubblica (es. Uptime Kuma) — non più
  nella sidebar di HA.
- Rimossi da `nginx.conf` l'allow-list ristretta al solo Supervisor e la
  traduzione `X-Ingress-Path` → `X-Forwarded-Prefix` (non più necessaria
  senza un prefisso di path). Mantenuto l'override dell'header `Host`
  verso la dashboard (resta necessario: lei bind sempre 127.0.0.1
  internamente, indipendentemente da come nginx è esposto fuori).
- `watchdog` torna a usare `[PORT:8099]` (ora si risolve correttamente:
  8099 è davvero in `ports:`).
- **Conseguenza di sicurezza esplicitamente accettata**: combinato con la
  0.3.3 (niente password), la dashboard non ha più **nessuna barriera di
  login** — solo l'isolamento della rete locale. Chiunque raggiunga
  l'IP del Pi sulla LAN ha accesso completo (shell, token di HA, chiavi
  API).

## 0.3.4

- **Fix critico**: dopo la 0.3.3 (niente più login), il pannello Ingress
  dava `{"detail":"Invalid Host header. Dashboard requests must use the
  bound hostname or the configured public hostname."}`. Causa: la
  dashboard rifiuta ogni richiesta il cui `Host` non combaci con
  l'interfaccia su cui è in ascolto (protezione anti-DNS-rebinding,
  **indipendente dal login** — bindiamo `127.0.0.1`, quindi accetta solo
  Host `localhost`/`127.0.0.1`/`::1`); il vecchio trucco Host/Origin
  rimosso in 0.3.3 soddisfaceva anche questo controllo per coincidenza.
  Corretto in `nginx.conf`: `proxy_set_header Host 127.0.0.1:8788;` (un
  Host letterale, genuinamente loopback — non riattiva il gate di
  autenticazione, che dipende solo dal bind/`public_url`, non dall'Host
  della richiesta). Verificato con build e run reali simulando l'Host
  reale del client (`<ip-di-home-assistant>:8123`): 200 OK, `auth_required:false`.

## 0.3.3

Scelta esplicita dell'utente che riduce ulteriormente le garanzie della
0.3.2 — vedi `DOCS.md` → "Modello di sicurezza":

- **Rimossa la password della dashboard** (`dashboard_password`,
  opzione e schema in `config.yaml`). La dashboard non registra più un
  provider di autenticazione: l'unica barriera per arrivarci resta il
  login di Home Assistant, dietro cui sta il pannello Ingress. Chiunque
  abbia un account HA (anche non admin) entra senza altra password.
- Rimosso di conseguenza il trucco Host/Origin sintetico in `nginx.conf`
  (serviva solo a forzare il gate di autenticazione ora non più presente)
  — nginx ora passa a monte l'header `Host` reale del client.
- Rimossa la generazione del secret di sessione (`.dashboard_secret`) in
  `init-hermes.sh`: non serve più senza un provider di autenticazione.

## 0.3.2

- **Fix critico**: il pannello Ingress dava sempre 404 dopo il login. Causa:
  la dashboard prefissa i propri redirect (es. verso `/login`) leggendo
  l'header standard `X-Forwarded-Prefix`, ma il Supervisor di HA manda
  invece `X-Ingress-Path` (header proprietario di HA) — senza traduzione,
  il redirect usciva come path assoluto senza prefisso, il browser lo
  seguiva fuori dal proxy di Ingress e finiva su un path che HA Core non
  conosce. Corretto in `nginx.conf`:
  `proxy_set_header X-Forwarded-Prefix $http_x_ingress_path;`.
  Verificato: con l'header simulato, il redirect ora esce correttamente
  prefissato (`/api/hassio_ingress/<token>/login` invece di `/login`).

## 0.3.1

- **Fix critico**: il `watchdog` in `config.yaml` puntava a
  `http://[HOST]:[PORT:8099]/api/health` — `[PORT:8099]` non si risolve
  perché 8099 (porta di Ingress) non è elencata in `ports:`. Il Supervisor
  colpiva un URL rotto, considerava l'App "non sana" e la riavviava in
  loop pochi secondi/minuti dopo ogni avvio riuscito. Trovato da un caso
  reale sul Pi (pannello Ingress sempre 404, log del Supervisor con stop
  puliti ripetuti subito dopo ogni "Avvio nginx"). Corretto usando la
  porta letterale: `http://[HOST]:8099/api/health`.

## 0.3.0

Scelte esplicite dell'utente che riducono le garanzie di immutabilità
della 0.2.0 — vedi `DOCS.md` → "Modello di sicurezza":

- Sostituito `hermes-webui` (nesquena) con la **dashboard nativa** di
  `hermes-agent` (comando `hermes dashboard`): più completa (sessioni,
  cron, profili, MCP dalla UI, review git), stesso bind
  `127.0.0.1:8788`.
- `hermes-agent` **non è più pinnato**: ogni build clona l'ultimo tag
  disponibile su GitHub, senza verificare un commit atteso.
- **Update dalla dashboard abilitato**: il pulsante "Update" (`git pull` +
  reinstall dentro `/opt/hermes-agent`) applica un aggiornamento senza
  rebuild Docker. Solo `/opt/hermes-agent` (non il resto di `/opt`) è
  scrivibile dall'utente `hermes` per permetterlo.
- Aggiunto uno stage Node 26/npm al Dockerfile per buildare il frontend
  della dashboard (`web/`, Vite/TypeScript); Node/npm restano
  nell'immagine finale per i rebuild del frontend che un futuro `hermes
  update` può innescare.
- Bloccati via `nginx.conf` due endpoint della dashboard che
  installavano dipendenze a runtime bypassando il blocco dei lazy
  install: setup dei provider di memoria cloud esterni e onboarding del
  bridge WhatsApp.
- `nginx.conf` riscrive gli header `Host`/`Origin` verso la dashboard a
  un valore sintetico fisso, così il login resta sempre obbligatorio
  (regola non negoziabile) a prescindere dall'URL reale con cui si apre
  HA — la dashboard nativa richiederebbe altrimenti login solo per bind
  non-loopback.
- Rinominata l'opzione `webui_password` in `dashboard_password`; rimossa
  `allowed_origins` (non più necessaria con il punto sopra).

## 0.2.0

- `hermes-agent` aggiornato a `v2026.9.24` (commit
  `f97608f178d1ffeca59860195ab7da295f7c8e5f`), da `v2026.8.13`: risolve
  un'incompatibilità di schema con `hermes-webui v0.51.137` (la lista
  sessioni nel pannello era disattivata per una colonna `source` mancante
  in `state.db`).
- Corretto un bug in `init-hermes.sh`: la scrittura di
  `ssh_authorized_keys` su file poteva abortire silenziosamente l'init
  sotto `set -e` per un'idiosincrasia di `bashio::config` (vedi commit).

## 0.1.0

- Prima versione: Hermes Agent (`v2026.8.13`) + hermes-webui (`v0.51.137`)
  come App locale per Home Assistant OS, pannello Ingress, CLI via SSH,
  utente non privilegiato `hermes`, accesso a HA limitato via MCP di
  default.
