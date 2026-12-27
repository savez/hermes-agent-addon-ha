# =============================================================================
# Hermes Agent — App per Home Assistant OS
#
# Immagine immutabile, `hermes-agent` compreso (dalla 0.8.0): ogni versione
# dell'App corrisponde a un tag di Hermes e al suo commit, verificato al
# build. L'update in-place di Hermes è chiuso (`.install_method` + /opt di
# root): il codice dell'agente cambia solo con una nuova versione dell'App.
# Vedi CLAUDE.md regole #2/#4 e DOCS.md → "Aggiornare".
# =============================================================================

ARG BUILD_FROM=ghcr.io/home-assistant/aarch64-base-debian:bookworm

# uv da immagine ufficiale Astral (niente `curl | sh`). Allineato all'uv che
# hermes-agent fissa in `pm/lock.json` al tag di HERMES_REF (0.13.5 per la
# v0.22.5, invariato alla v1.1.1): il suo `uv.lock` è passato a `revision = 5` con il commit "uv
# resolution works again on newest uv", e va letto da un uv recente quanto
# quello che l'ha scritto. Da ricontrollare a ogni salto di versione.
# Per un pin ancora più stretto aggiungi il digest: ghcr.io/astral-sh/uv:0.13.5@sha256:...
FROM ghcr.io/astral-sh/uv:0.13.5 AS uv

# Node per la build del frontend della dashboard (`web/`, Vite/TypeScript).
# hermes-agent pinna il proprio toolchain a Node 26 ovunque (vedi il
# Dockerfile ufficiale del progetto): stessa scelta qui. Serve anche nello
# stage runtime, non solo in build: la TUI raggiungibile via SSH gira con
# node (`ui-tui/dist`, vedi CHANGELOG 0.7.4).
FROM node:26-bookworm-slim AS node_source

# ─── Stage 1: builder (Python/venv) ────────────────────────────────────────
FROM ${BUILD_FROM} AS builder

# /bin/sh sull'immagine base Debian è dash, che non supporta
# `set -o pipefail` e altre estensioni bash usate nei RUN sotto. bash è
# già presente nell'immagine base (lo richiedono gli
# script bashio dello stage runtime).
SHELL ["/bin/bash", "-c"]

# Versione di hermes-agent: tag e commit atteso, una coppia per versione
# dell'App. Se il tag a monte non punta più a HERMES_COMMIT (spostato o
# manomesso) il build si ferma. Al salto di versione si aggiornano insieme a
# HA_PLUGIN_SHA (sotto) e si ricontrolla PYTHON_VERSION — checklist in
# CLAUDE.md.
ARG HERMES_REPO=https://github.com/NousResearch/hermes-agent.git
ARG HERMES_REF=v1.1.1
ARG HERMES_COMMIT=4f19896848cf7d09d934ec99c12f1c2e6c7de6ec
# Extra di hermes-agent installati in fase di build. I provider non elencati
# qui non potranno essere installati a runtime (lazy install disattivato).
# OpenAI / OpenRouter / endpoint compatibili OpenAI sono già nel core.
# `messaging` (telegram/discord/slack) NON è dentro `all`: upstream l'ha tolto
# il 2026-05-12 perché conta di installarlo pigramente al primo uso. Noi i lazy
# install li abbiamo disattivati (regola #9), quindi senza questo extra
# l'adattatore Telegram non si crea mai e il gateway logga "Platform 'Telegram'
# requirements not met" / "No adapter available for telegram" — diagnosticato
# via SSH sul Pi reale il 2026-09-26 (T7).
ARG HERMES_EXTRAS="--extra all --extra anthropic --extra messaging"
# La versione deve corrispondere a quella per cui è stato risolto `uv.lock`,
# non a quella che `requires-python` dichiara ammissibile: `uv sync --frozen`
# pretende l'ambiente del lock e rifiuta gli altri. Il lock della v0.21.7 dice
# `requires-python = ">=3.11, <3.15"` ma ha
# `resolution-markers = ["python_full_version >= '3.14' ..."]`, quindi con la
# 3.12 il build muore con "The current Python platform is not compatible with
# the lockfile's supported environments" (incidente del 2026-10-12). Il lock
# della v0.22.2 ha gli stessi marker (verificato il 2026-10-21), e così quello
# della v0.22.5 (verificato il 2026-10-27) e della v0.23.1 (verificato il
# 2026-11-11) e della v1.1.1 (verificato il 2026-12-27). Da ricontrollare a
# ogni salto di versione di hermes-agent.
ARG PYTHON_VERSION=3.14

ENV DEBIAN_FRONTEND=noninteractive \
    UV_PYTHON_INSTALL_DIR=/opt/python \
    UV_PYTHON_PREFERENCE=only-managed \
    UV_LINK_MODE=copy \
    UV_COMPILE_BYTECODE=1 \
    UV_NO_CACHE=1

COPY --from=uv /uv /uvx /usr/local/bin/

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        git \
    && rm -rf /var/lib/apt/lists/*

# Clona il tag fissato e verifica che punti al commit atteso: un tag spostato
# a monte ferma il build invece di consegnare un'immagine diversa da quella
# provata. `--filter=tree:0` tiene la storia dei commit (git describe e le
# informazioni di versione di Hermes la leggono) senza gli alberi delle
# versioni passate: `.git` passa da ~1.1GB a ~130MB.
RUN set -eu; \
    git clone --filter=tree:0 --branch "${HERMES_REF}" "${HERMES_REPO}" /opt/hermes-agent; \
    found="$(git -C /opt/hermes-agent rev-parse HEAD)"; \
    if [ "${found}" != "${HERMES_COMMIT}" ]; then \
        echo "hermes-agent: ${HERMES_REF} punta a ${found}, atteso ${HERMES_COMMIT}" >&2; \
        exit 1; \
    fi; \
    echo "hermes-agent: ${HERMES_REF} = ${found} (verificato)"

# Plugin ufficiale Home Assistant, usato solo con `ha_access: full`
# (render_config.py lo collega in /data/hermes/plugins). Il toolset
# `homeassistant` è uscito dal core di Hermes nella v0.21.6 e a monte si
# installa dal catalogo al primo avvio, ma solo con i lazy install attivi: da
# noi sono spenti (regola #9), quindi lo mettiamo nell'immagine. Lo SHA è
# quello di `plugin-catalog/homeassistant.yaml` di HERMES_REF (versione 2.0.6):
# va riallineato a ogni salto di versione di Hermes. Unica dipendenza aiohttp,
# già nel venv (controllo di import sotto).
ARG HA_PLUGIN_REPO=https://github.com/NousResearch/hermes-official-plugins.git
ARG HA_PLUGIN_SHA=29d4315d151fed9cd4c8c4e196f3dc5007ad4167
RUN set -eu; \
    git clone --filter=blob:none --no-checkout "${HA_PLUGIN_REPO}" /tmp/official-plugins; \
    git -C /tmp/official-plugins checkout -q "${HA_PLUGIN_SHA}" -- homeassistant; \
    mkdir -p /opt/hermes-ha-plugins; \
    cp -a /tmp/official-plugins/homeassistant /opt/hermes-ha-plugins/homeassistant; \
    rm -rf /opt/hermes-ha-plugins/homeassistant/tests /tmp/official-plugins; \
    test -f /opt/hermes-ha-plugins/homeassistant/plugin.yaml

# himalaya: client IMAP/SMTP da riga di comando, richiesto dalla skill `email`
# inclusa in Hermes (prerequisito `commands: [himalaya]`). Resta a v1.2.0 di
# proposito: la v2 ha cambiato la CLI (`mailbox` al posto di `folder`, niente
# `template`) e la skill di Hermes descrive ancora la v1. Binario statico
# (musl), nessuna libreria da aggiungere; i checksum sono quelli degli asset
# GitHub della release, calcolati il 2026-10-26 e confermati identici sul Pi.
# Va nell'immagine perché non si installa a runtime (regola #9).
# `uname -m` coincide con i nomi degli asset: aarch64 e x86_64.
ARG HIMALAYA_VERSION=v1.2.0
ARG HIMALAYA_SHA256_AARCH64=643020b220991fac67726f3be11310fcf806e757feadbbab3efbddd713597872
ARG HIMALAYA_SHA256_X86_64=e04e6382e3e664ef34b01afa1a2216113194a2975d2859727647b22d9b36d4e4
RUN set -eu; \
    arch="$(uname -m)"; \
    case "${arch}" in \
        aarch64) want="${HIMALAYA_SHA256_AARCH64}" ;; \
        x86_64)  want="${HIMALAYA_SHA256_X86_64}" ;; \
        *) echo "himalaya: architettura ${arch} non supportata" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/himalaya.tgz \
        "https://github.com/pimalaya/himalaya/releases/download/${HIMALAYA_VERSION}/himalaya.${arch}-linux.tgz"; \
    echo "${want}  /tmp/himalaya.tgz" | sha256sum -c -; \
    mkdir -p /tmp/himalaya; \
    tar -xzf /tmp/himalaya.tgz -C /tmp/himalaya himalaya; \
    install -m 0755 /tmp/himalaya/himalaya /usr/local/bin/himalaya; \
    rm -rf /tmp/himalaya /tmp/himalaya.tgz; \
    himalaya --version

# Python gestito da uv + venv dell'agent dal lockfile upstream (--frozen:
# nessuna risoluzione di dipendenze, solo le versioni pinnate in uv.lock).
# La dashboard (frontend Vite + backend FastAPI) è dentro hermes-agent
# stesso: nessun secondo progetto da clonare/gestire separatamente.
#
# numpy è aggiunto a parte perché non sta nel lockfile di Hermes: è la
# dipendenza opzionale del provider di memoria `holographic`, che senza di
# essa degrada **in silenzio** a sola ricerca full-text — `_HAS_NUMPY=False`
# azzera il peso HRR e fa ricadere `probe`, `related` e `reason` su FTS5
# (plugins/memory/holographic/retrieval.py). Installarla a runtime non è
# possibile (regola #9, e il venv è di root).
# Costa 68 MB; va nel venv dell'agent, non in un venv separato, perché è
# quello da cui Hermes importa.
#
# pyyaml è una dipendenza **nostra**: `render_config.py` fa `import yaml` e
# gira con questo stesso venv (`init-hermes.sh`: `PY=/opt/hermes-agent/.venv/
# bin/python`). Finora la prendevamo in prestito dalle dipendenze transitive
# di hermes-agent, e si è rotta appena upstream è passato da PyYAML a
# `ruamel.yaml` nella v0.21.7: il build si è fermato su `ModuleNotFoundError:
# No module named 'yaml'` (2026-10-12). Dipendere da una transitiva altrui è
# una fragilità silenziosa — qui la dichiariamo.
#
# Il controllo di import sotto non è decorativo: è ciò che ha fermato il build
# invece di consegnare un'immagine che si costruisce e poi non parte, perché
# `init-hermes.sh` esegue `render_config.py` a ogni avvio.
WORKDIR /opt/hermes-agent
RUN set -eux; \
    uv python install "${PYTHON_VERSION}"; \
    uv sync --frozen --python "${PYTHON_VERSION}" ${HERMES_EXTRAS}; \
    uv pip install --python .venv/bin/python numpy pyyaml; \
    .venv/bin/python -c "import yaml, cryptography, fastapi, uvicorn, numpy, aiohttp"; \
    rm -rf /opt/hermes-agent/tests /opt/hermes-agent/website /opt/hermes-agent/docs

# ─── Stage 2: runtime ───────────────────────────────────────────────────────
FROM ${BUILD_FROM}

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    HERMES_HOME=/data/hermes \
    HERMES_WRITE_SAFE_ROOT=/data/hermes \
    HERMES_DISABLE_LAZY_INSTALLS=1 \
    # TUI precompilata al build (vedi sotto) e node dell'immagine: senza
    # HERMES_NODE Hermes cerca node tramite il proprio package manager, che
    # con i lazy install spenti rifiuta.
    HERMES_TUI_DIR=/opt/hermes-tui \
    HERMES_NODE=/usr/local/bin/node

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        # git resta nell'immagine finale: l'update in-place è chiuso dalla
        # 0.8.0, ma Hermes legge le informazioni di versione dal checkout e
        # può usare git per altre funzioni. Toglierlo richiede prima di
        # verificare chi lo usa a monte.
        git \
        # Font per il plugin image-render (SVG -> PNG/JPG): senza nessun font
        # resvg scarta in silenzio ogni <text> e i grafici escono senza
        # etichette. DejaVu copre sans, serif e mono con accenti; il plugin
        # mappa su questi le famiglie generiche e quelle sconosciute.
        fonts-dejavu-core \
        libatomic1 \
        nginx-light \
        openssh-server \
        ripgrep \
    && rm -rf /var/lib/apt/lists/* \
    # Le host key generate dal pacchetto finirebbero nell'immagine: le
    # rigeneriamo al primo avvio in /data/ssh (persistenti).
    && rm -f /etc/ssh/ssh_host_* \
    # Utente non privilegiato che esegue agent, dashboard e sessioni SSH.
    # Password '*' = nessuna password ma account NON bloccato: con
    # UsePAM no, sshd rifiuta anche le chiavi per gli account bloccati ('!').
    && useradd --uid 1000 --no-create-home --home-dir /data/hermes/home \
        --shell /bin/bash hermes \
    && usermod -p '*' hermes

# Node/npm nell'immagine finale (non solo in build): servono a `hermes
# update` per ricostruire il frontend dopo un futuro `git pull` a runtime.
COPY --from=node_source /usr/local/bin/node /usr/local/bin/node
COPY --from=node_source /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -sf /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -sf /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

COPY --from=builder /opt/python        /opt/python
COPY --from=builder /opt/hermes-agent  /opt/hermes-agent
COPY --from=builder /opt/hermes-ha-plugins /opt/hermes-ha-plugins
COPY --from=builder /usr/local/bin/himalaya /usr/local/bin/himalaya

# Build del frontend della dashboard (Vite/TypeScript in hermes-agent/web).
# Dalla v0.23.0 il monorepo usa pnpm, non più npm: `package.json` non ha più
# `workspaces`, il `preinstall` esce con errore se l'agente non è esattamente
# il pnpm di `pm/lock.json` e `engines.npm` rifiuta npm. L'installazione passa
# da `scripts/build/node-deps.mjs --workspace ui-tui --workspace web`, come
# nel Dockerfile ufficiale: installa solo i due workspace che servono ed evita
# apps/desktop e la sua node-pty, un addon nativo che richiede un python3 di
# sistema per compilare (non presente in questa immagine, e comunque inutile:
# il dashboard usa ptyprocess Python lato backend, xterm.js lato frontend —
# niente PTY di Node qui). node_modules si cancella a fine build (vedi sotto).
WORKDIR /opt/hermes-agent

# Fix per le pagine che restavano vuote sotto Ingress (System/Chat — vedi
# CHANGELOG 0.5.2): Vite fissa in fase di build l'URL assoluto "/assets/..."
# dentro i chunk JS delle pagine caricate on-demand, ignorando qualunque
# prefisso di Ingress. La riscrittura server-side di hermes-agent
# (X-Forwarded-Prefix → prefisso nell'HTML) non può toccare quei file già
# compilati. `patches/vite-base-path-runtime.snippet` aggiunge un
# `experimental.renderBuiltUrl` che calcola quell'URL a runtime nel browser
# usando `window.__HERMES_BASE_PATH__` (variabile che hermes-agent inietta
# già correttamente ad ogni richiesta). Applicata con `sed` al build: al salto
# di versione di Hermes va controllato che `web/vite.config.ts` non sia
# cambiato a monte (checklist in CLAUDE.md); il `grep -q` sotto ferma il
# build se l'ancora non c'è più.
COPY patches/vite-base-path-runtime.snippet /tmp/vite-base-path-runtime.snippet
RUN set -eux; \
    sed -i '/^export default defineConfig({$/r /tmp/vite-base-path-runtime.snippet' web/vite.config.ts; \
    grep -q 'HERMES_BASE_PATH' web/vite.config.ts; \
    rm /tmp/vite-base-path-runtime.snippet

# pnpm è lo strumento di build del frontend, non serve a runtime: si scarica
# nello stesso RUN e si cancella a fine build. Versione e checksum sono quelli
# che `pm/lock.json` di HERMES_REF fissa per linux-arm64 e linux-x64 (12.15.0
# alla v0.23.1, invariato alla v1.1.1): `node-deps.mjs` rifiuta qualunque altro pnpm. Il tarball
# `@pnpm/exe` contiene l'eseguibile nativo e il suo package.json, da cui
# `node-deps.mjs` legge la versione. Store e cache stanno in /tmp/pnpm-xdg,
# cancellato nello stesso RUN, perché non finiscano nel layer.
#
# Servono DUE workspace, non solo `web`. Dalla v0.21.7 la dashboard, prima di
# partire, chiama `scripts/build/node-deps.mjs --workspace ui-tui --workspace
# web`: se le dipendenze di uno dei due mancano solleva "Workspace
# dependencies are stale or missing and lazy installs are disabled" e il
# servizio **riparte in ciclo** (regola #9: i lazy install sono spenti, quindi
# non può rimediare da sé). Con il solo `web` installato l'immagine si
# costruisce benissimo e la dashboard non parte mai — incidente del
# 2026-10-12. Il `test -d ui-tui/node_modules` sotto è lì per far fallire il
# build invece di consegnare quel ciclo.
#
# La Webapp (il Desktop di Hermes nel browser, `apps/desktop/dist-webapp`) si
# compila con la ricetta sorgente `apps/desktop/scripts/build-webapp.mjs`, che
# installa le dipendenze di Desktop in un workspace privato `.build/` (~1 GB,
# cancellato nello stesso RUN come i node_modules). Dalla v1.0.0 la dashboard
# è deprecata e la Webapp è servita dal gateway (CLAUDE.md, CHANGELOG 0.11.0).
#
# La TUI (chat della dashboard e `hermes --tui` via SSH) va compilata QUI.
# Senza un bundle pronto Hermes la compila al primo uso dentro
# /opt/hermes-agent/ui-tui/dist, cosa impossibile con /opt di root e i lazy
# install spenti: `_make_tui_argv` muore con "npm: not installed and lazy
# installs are disabled" (riprodotto nell'immagine di prova il 2026-10-21; sul
# Pi la TUI non partiva più dal salto a v0.21.7). Stesso schema dell'immagine
# ufficiale: `scripts/build/tui.mjs --out`, poi HERMES_TUI_DIR punta lì (ENV
# sotto e /usr/local/bin/hermes).
#
# Il frontend si compila con `scripts/build/web.mjs` senza argomenti, che
# scrive in `hermes_cli/web_dist` (dove `--skip-build` lo cerca) con le icone
# già nell'albero (`web/public`).
#
# Dalla 0.8.6 i node_modules si cancellano nello STESSO RUN, a build finito
# (in un RUN separato resterebbero nel layer di sopra): ~440 MB su ~2 GB.
# A runtime non servono: la TUI compilata importa solo moduli interni di Node
# e il frontend è già impacchettato in web_dist. Vale SOLO perché la
# dashboard parte con `--skip-build` (la 0.10.0 la lanciava da s6-rc.d/dashboard/run,
# dalla 0.11.0 la dashboard non gira più): senza, Hermes richiama node-deps.mjs e
# si torna al ciclo di riavvii del 2026-10-12.
# Con pnpm la cancellazione include anche lo store (/tmp/pnpm-xdg).
ARG PNPM_VERSION=12.15.0
ARG PNPM_SHA256_AARCH64=8117d65f28e627e949d5fc65d63342266326826a56fa374317bf13fe1166a50e
ARG PNPM_SHA256_X86_64=402f7045b1e0587acb1542f18d38afbccb6babf3c7451394e6fb3d9f0160c6ca
RUN set -eux; \
    arch="$(uname -m)"; \
    case "${arch}" in \
        aarch64) want="${PNPM_SHA256_AARCH64}"; pkg=linux-arm64 ;; \
        x86_64)  want="${PNPM_SHA256_X86_64}";  pkg=linux-x64 ;; \
        *) echo "pnpm: architettura ${arch} non supportata" >&2; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/pnpm.tgz \
        "https://registry.npmjs.org/@pnpm/exe.${pkg}/-/exe.${pkg}-${PNPM_VERSION}.tgz"; \
    echo "${want}  /tmp/pnpm.tgz" | sha256sum -c -; \
    mkdir -p /opt/pnpm; \
    tar -xzf /tmp/pnpm.tgz -C /opt/pnpm --strip-components=1 package/pnpm package/package.json; \
    rm /tmp/pnpm.tgz; \
    ln -s /opt/pnpm/pnpm /usr/local/bin/pnpm; \
    pnpm --version; \
    export XDG_DATA_HOME=/tmp/pnpm-xdg/data XDG_CACHE_HOME=/tmp/pnpm-xdg/cache XDG_STATE_HOME=/tmp/pnpm-xdg/state; \
    node scripts/build/node-deps.mjs --source /opt/hermes-agent --workspace ui-tui --workspace web; \
    test -d ui-tui/node_modules; \
    node scripts/build/web.mjs; \
    test -f hermes_cli/web_dist/index.html; \
    grep -q 'HERMES_BASE_PATH' hermes_cli/web_dist/assets/index-*.js; \
    node scripts/build/tui.mjs --source /opt/hermes-agent --out /opt/hermes-tui; \
    test -f /opt/hermes-tui/dist/entry.js; \
    node apps/desktop/scripts/build-webapp.mjs; \
    test -f apps/desktop/dist-webapp/index.html; \
    rm -rf node_modules web/node_modules ui-tui/node_modules ui-tui/packages/*/node_modules \
        apps/*/node_modules .build /tmp/pnpm-xdg /opt/pnpm /usr/local/bin/pnpm

# rootfs porta anche i plugin dell'App (/opt/hermes-app-plugins, oggi solo
# image-render): codice nostro, collegato nei profili da render_config.py e
# di root come tutto /opt (chown sotto).
COPY rootfs /

# I permessi di esecuzione si perdono facilmente copiando via Samba: li
# reimpostiamo qui invece di affidarci ai file sorgente.
RUN chmod 0755 \
        /etc/s6-overlay/scripts/init-hermes.sh \
        /etc/s6-overlay/s6-rc.d/main-hermes/run \
        /etc/s6-overlay/s6-rc.d/nginx/run \
        /etc/s6-overlay/s6-rc.d/nginx/finish \
        /etc/s6-overlay/s6-rc.d/sshd/run \
        /usr/local/bin/hermes \
    && chmod 0644 /usr/local/lib/hermes-ha/render_config.py /etc/ssh/sshd_config \
    # Update in-place di Hermes chiuso (regola #4). La stamp `docker` è
    # l'interfaccia prevista a monte per le installazioni gestite da
    # un'immagine: `detect_install_method` la legge per prima, `hermes update`
    # rifiuta (update_contract.evaluate_update_admission) e la dashboard
    # risponde `can_apply: false`. Gli altri effetti sono solo testi di
    # suggerimento (che citano `docker pull`: per noi vuol dire "aggiorna
    # l'App"). La barriera vera è la proprietà di root qui sotto.
    && printf 'docker\n' > /opt/hermes-agent/.install_method \
    # Con /opt di sola lettura Python non può più salvare i .pyc a runtime:
    # li compiliamo qui, venv compreso (le librerie di terze parti sono il
    # grosso degli import). Fatto in questo stage, dopo ogni COPY, perché i
    # .pyc vengono validati sul mtime dei sorgenti.
    && /opt/hermes-agent/.venv/bin/python -m compileall -q \
        -x '/(node_modules|\.git)/' /opt/hermes-agent /opt/hermes-ha-plugins \
        /opt/hermes-app-plugins >/dev/null \
    # Con il checkout di root, git eseguito da `hermes` rifiuta il repository
    # ("detected dubious ownership") e Hermes non riesce più a leggere la
    # propria versione: `hermes --version` diceva `vunknown` (verificato
    # nell'immagine di prova il 2026-10-21). Il repository è nostro e in sola
    # lettura: lo dichiariamo sicuro per tutti gli utenti.
    && git config --system --add safe.directory /opt/hermes-agent \
    # Tutto /opt è di root e non scrivibile da `hermes`, senza eccezioni.
    && chown -R root:root /opt \
    && chmod -R go-w /opt

# Nessun CMD: l'ENTRYPOINT /init dell'immagine base avvia s6-overlay, che
# esegue i servizi definiti in /etc/s6-overlay/s6-rc.d.
