# Linee guida del progetto — hermes-ha-app

Add-on locale per Home Assistant OS che esegue
[Hermes Agent](https://github.com/NousResearch/hermes-agent) con la sua
Webapp (il Desktop di Hermes nel browser) come pannello Ingress e una CLI
raggiungibile via SSH. Fino alla 0.10.0 il pannello era la dashboard nativa,
deprecata a monte dalla v1.0.0.
Target di riferimento: Raspberry Pi 5 (aarch64) con HA OS, immagine
costruita dal Supervisor sul dispositivo.

Questo file è il contratto di progetto: spiega **cosa** è stato deciso e
soprattutto **perché**. Serve a chi contribuisce e agli assistenti di
programmazione che lavorano su questo repo. Le modifiche utente sono
documentate in [`hermes_agent/DOCS.md`](hermes_agent/DOCS.md), la storia
delle correzioni in [`hermes_agent/CHANGELOG.md`](hermes_agent/CHANGELOG.md).

## Principio di fondo

Hermes Agent è nato per la postazione di uno sviluppatore: si aspetta di
essere servito dalla radice di un dominio, raggiungibile in loopback, libero
di scrivere dove serve e di installare dipendenze al primo uso. Home
Assistant è l'opposto: proxy su sotto-path, processo non privilegiato,
immagine immutabile. **Quasi tutti i problemi di questo add-on nascono da
quello scarto**, e il `CHANGELOG` è in buona parte il diario di quegli
scontri. Prima di dare la colpa a Ingress o a s6, cerca l'assunzione
implicita.

## Regole

Ognuna chiude un problema concreto. Non cambiarle senza capire cosa
proteggono; dove una regola è un compromesso, il compromesso è dichiarato.

1. **Build sempre locale, nessuna immagine precompilata.** Niente chiave
   `image:` in `config.yaml`: il Supervisor costruisce l'immagine dal
   `Dockerfile` sul dispositivo. Niente `curl | sh`.
2. **Una versione dell'App = una versione di `hermes-agent`.** Il
   `Dockerfile` fissa `HERMES_REF` (tag) e `HERMES_COMMIT`, e il build si
   ferma se il tag non punta a quel commit. Dalla 0.8.0: seguire in
   automatico l'ultima release non portava correzioni gratis, portava
   rotture non verificate (il salto a v0.21.7 ha richiesto tre release,
   0.7.2–0.7.4). Il compromesso dichiarato ora è l'opposto: le correzioni a
   monte, anche di sicurezza, arrivano solo con una nuova versione
   dell'App. Al salto di versione segui la checklist in fondo.
3. **Il canale di aggiornamento è `stable`**, imposto da `render_config.py`.
   Con l'update in-place chiuso (regola 4) è una seconda difesa: per
   un'installazione da sorgente il default di Hermes è seguire il branch di
   sviluppo, e un Update reale ha portato il checkout migliaia di commit dopo
   l'ultimo tag, rompendo l'assistente. Non rimuovere quella chiave.
4. **Agent, dashboard e sessioni SSH girano come utente non privilegiato**
   (`hermes`, uid 1000), mai root. `/opt` è interamente di root e non
   scrivibile, `/opt/hermes-agent` compreso. L'update in-place di Hermes è
   chiuso: la stamp `/opt/hermes-agent/.install_method` (`docker`) lo fa
   rifiutare a Hermes stesso, la proprietà di root lo rende impossibile. I
   `.pyc` sono compilati al build. Non riaprire `/opt` in scrittura.
5. **L'unico ingresso è nginx sulla porta di Ingress**, con allow-list al
   solo Supervisor (`allow 172.30.32.2; allow 127.0.0.1; deny all;`). La
   dashboard ascolta esclusivamente su `127.0.0.1`. Ingress è preferito a una
   porta pubblica perché è l'unico modo di avere l'identità dell'utente di
   Home Assistant a monte dell'add-on.
6. **nginx tocca solo ciò che serve a far funzionare Ingress**: rimuove
   l'header di frame-blocking, traduce `X-Ingress-Path` nello standard
   `X-Forwarded-Prefix`, e riscrive `Host` e `Origin` verso `127.0.0.1:8788`.
   Quest'ultimo non è cosmetico: la dashboard ripete un controllo
   anti-DNS-rebinding sull'`Origin` per le sole rotte WebSocket, dove il
   middleware HTTP non gira, e senza la riscrittura terminale e pannello
   laterale vengono rifiutati con 403. La Content-Security-Policy non si
   tocca, tranne una direttiva: la Webapp risponde con `frame-ancestors
   'none'` e il browser rifiuta l'iframe di Home Assistant ("non può aprire
   questa pagina", riprodotto con Chrome in un iframe di prova), quindi nginx
   la riscrive in `frame-ancestors 'self'` (`map` su
   `$upstream_http_content_security_policy`) e lascia il resto com'è: gli
   hash degli script li calcola il server a ogni risposta. Seconda eccezione
   dichiarata, dalla v1.0.0: nginx consegna al browser il
   token di sessione, che Hermes non mette più nella pagina (il link di
   lancio monouso esiste solo su un terminale, e sotto Ingress nessuno lo
   vede: `/api/*` darebbe 401). Lo fa servendo `hermes-ha-session.js`
   (scrive il token nella `sessionStorage` della scheda, alla chiave che
   usa la pagina di lancio della Webapp) e aggiungendo un `<script src>` a
   quel file in fondo al `<head>` con `sub_filter`. Deve essere un file e
   non uno script inline, perché la Webapp risponde con una CSP
   (`script-src 'self'` più due hash) che bloccherebbe l'inline. Il token è
   generato a ogni avvio da `main-hermes/run` in
   `/run/hermes-dashboard-token` (stabile se s6 riavvia solo il gateway),
   letto dal gateway con `file:` e da `nginx/run` per l'include. Non
   metterlo mai in un log o in un file sotto `/data`. L'access log **non** deve contenere il prefisso di Ingress, che
   include il token di sessione.
7. **La dashboard non ha una password propria**: l'unica barriera è il login
   di Home Assistant, dietro cui sta il pannello Ingress. È il compromesso
   più importante da conoscere prima di installare: chi ha un account su
   quell'istanza di Home Assistant, **anche non amministratore**, arriva a
   una shell nel container, al token di HA e alle chiavi API dei provider.
   Se l'istanza ha più utenti, valuta prima `panel_admin` e la separazione
   degli account.
8. **Default prudenti sull'accesso a Home Assistant**: `ha_access: mcp`
   (solo le entità esposte ad Assist, solo intent) e
   `allow_shell_tools: false`. Con i toolset `terminal`, `code_execution` e
   `file` disattivati l'agente non può leggere il token di HA da
   `/data/hermes/.env`. La modalità `full` aggiunge l'API REST completa di
   Core — qualsiasi servizio, qualsiasi entità — e va scelta sapendolo. Dalla
   v0.21.6 di Hermes quell'accesso passa dal plugin ufficiale
   `homeassistant`, incluso nell'immagine in `/opt/hermes-ha-plugins` allo
   SHA del catalogo e collegato da `render_config.py` solo in `full`. Il
   plugin rifiuta da sé i domini che eseguono codice o fanno richieste di
   rete (`shell_command`, `command_line`, `python_script`, `pyscript`,
   `hassio`, `rest_command`).
9. **Nessuna installazione di pacchetti a runtime**
   (`security.allow_lazy_installs: false`, `HERMES_DISABLE_LAZY_INSTALLS=1`).
   È il prezzo dell'immagine immutabile: i provider si aggiungono con l'ARG
   `HERMES_EXTRAS` e un rebuild. Diverse funzioni di Hermes contano invece
   sul "lazy install" (i canali di messaggistica sono nell'extra `messaging`,
   escluso da `all` a monte): se qualcosa risulta "requirements not met", la
   risposta è un extra in più, non allentare questa regola. Lo stesso vale
   per le funzioni uscite dal core verso il catalogo dei plugin: si mettono
   nell'immagine a uno SHA fissato (com'è fatto per `homeassistant`), non si
   lasciano installare a Hermes a runtime.
10. **Il token di HA non compare nei file di configurazione**: l'MCP usa
    `${HERMES_HA_TOKEN}`, che Hermes interpola dall'ambiente leggendo
    `/data/hermes/.env`. Il token del Supervisor cambia a ogni avvio, quindi
    `init-hermes.sh` lo riscrive — in tutti i profili, non solo nel
    principale.
11. **sshd: solo chiave, solo utente `hermes`**, `authorized_keys` fuori da
    `/data/hermes` e di proprietà di root; unico port-forwarding permesso
    `127.0.0.1:8788`. Senza chiavi configurate, sshd non parte affatto.
12. **I servizi sono gestiti da s6-overlay** (`rootfs/etc/s6-overlay/s6-rc.d`),
    non da loop bash in background. Il gateway è il servizio **statico**
    `main-hermes`: Hermes proverebbe a registrarsi da sé come servizio
    dinamico scrivendo nella scandir del supervisore, che è di root —
    aprirla sarebbe una scorciatoia da utente non privilegiato a root, perché
    s6 esegue come root qualunque servizio trovi lì. Il servizio statico deve
    esportare `HERMES_S6_SUPERVISED_CHILD=1`, altrimenti `gateway run`
    rimbalza proprio su quella registrazione. Conseguenza: senza lo slot
    dinamico il controllo preliminare di Hermes si rifiuta di multiplexare i
    profili, per questo `render_config.py` dichiara
    `gateway.multiplex_profiles: true` — lecito qui perché il gateway è
    garantito unico.

## Salto di versione di Hermes

Da fare tutto insieme, in una nuova versione dell'App:

1. `HERMES_REF` e `HERMES_COMMIT` nel `Dockerfile` (commit con
   `git rev-parse <tag>^{commit}`), e la docstring di
   `tests/test_toolsets_live.py`.
2. `HA_PLUGIN_SHA`: lo SHA di `plugin-catalog/homeassistant.yaml` al nuovo
   tag.
3. `resolution-markers` di `uv.lock` contro `PYTHON_VERSION`, e la versione
   di uv (`FROM ghcr.io/astral-sh/uv:...`) contro quella che `pm/lock.json`
   fissa al nuovo tag: un `uv.lock` scritto da un uv più recente può non
   essere letto da uno vecchio (dalla v0.22.5 il lock è `revision = 5`).
   Dalla v0.23.0 il frontend si installa con pnpm, non npm: `PNPM_VERSION` e
   i due `PNPM_SHA256_*` del `Dockerfile` vanno riallineati al blocco `pnpm` di
   `pm/lock.json` (artefatto `@pnpm/exe` per linux-arm64 e linux-x64), perché
   `node-deps.mjs` rifiuta qualunque altro pnpm.
4. Diff fra il vecchio e il nuovo tag dei punti di contatto: `web/vite.config.ts`
   (patch di Ingress), workspace e `engines` di `package.json`, extra in
   `pyproject.toml`, `scripts/build/node-deps.mjs`, `pm/lock.json`,
   `hermes_cli/gateway_multiplex_mode.py`, `hermes_cli/update_contract.py`,
   `hermes_cli/web_server.py` e, dalla v0.22.5, `hermes_cli/web_server_boundary.py`
   (controlli su Host e Origin). Più le note di rilascio e
   `LEFT_CORE` in `hermes_cli/left_core_migration.py`, cercando funzioni
   uscite dal core.
5. Build arm64 in locale. Nell'immagine non ci sono `node_modules` (dalla
   0.8.6): controlla che la Webapp (gateway con `webapp.enabled`), terminale, chat e
   `hermes --tui` partano senza "stale or missing" o "Cannot find module".
   Dalla v1.0.0 controlla anche che l'HTML servito da nginx contenga
   `__HERMES_SESSION_TOKEN__` e che `/api/config` risponda 200 col token e
   401 senza: se a monte cambia il modo di consegnare il token, il pannello
   si carica ma resta vuoto.
6. Verifica sul dispositivo con `docs/CHECKLIST-PI.md`.

## Convenzioni

- Testi rivolti all'utente (log, `DOCS.md`, traduzioni `it`) in italiano;
  identificatori, nomi di file e commenti nel codice in italiano o inglese
  purché coerenti col file.
- Script dei servizi: shebang `#!/command/with-contenv bashio`.
- I permessi di esecuzione si impostano nel `Dockerfile`: non fare
  affidamento sui bit dei file sorgente, si perdono copiando via Samba.
- **Ogni affermazione "funziona" va accompagnata da come è stata
  verificata.** Se non è verificabile senza il dispositivo, dirlo. Questa
  regola nasce da un fix applicato su un'ipotesi non verificata che si è
  rivelato completamente inerte: il log diagnostico aggiunto insieme è ciò
  che ha permesso di scoprirlo.
