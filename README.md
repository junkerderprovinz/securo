<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/banner-dark.png">
    <img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/banner.png" alt="Securo" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/junkerderprovinz/securo/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/securo/build.yml?label=Build&style=for-the-badge&logo=githubactions&logoColor=white" alt="Build" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/securo/actions/workflows/lint.yml"><img src="https://img.shields.io/github/actions/workflow/status/junkerderprovinz/securo/lint.yml?label=Lint&style=for-the-badge&logo=githubactions&logoColor=white" alt="Lint" height="36"></a>&nbsp;
  <a href="https://hub.docker.com/r/junkerderprovinz/securo"><img src="https://img.shields.io/docker/pulls/junkerderprovinz/securo?style=for-the-badge&logo=docker&logoColor=white&label=Pulls&color=6767e7" alt="Docker Pulls" height="36"></a>&nbsp;
  <a href="https://github.com/junkerderprovinz/securo/pkgs/container/securo"><img src="https://img.shields.io/badge/Arch-amd64%20%7C%20arm64-success?style=for-the-badge&logo=linux&logoColor=white" alt="Arch" height="36"></a>&nbsp;
  <a href="https://github.com/securo-finance/securo"><img src="https://img.shields.io/badge/Upstream-Securo-6767e7?style=for-the-badge&logoColor=white" alt="Securo" height="36"></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=for-the-badge&logo=gnu&logoColor=white" alt="License: AGPL-3.0" height="36"></a>
</p>

<br>

<p align="center">
The <b>Securo</b> personal finance manager on Unraid, from a single template. It uses the PostgreSQL
and Redis you already run, or brings its own when you have none.
</p>

<br>

<p><a id="table-of-contents" href="#table-of-contents"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/table-of-contents-dark.svg"><img src=".github/assets/sections/table-of-contents.svg" alt="Table of Contents" width="100%"></picture></a></p>

1. [Download](#1-download)
2. [Support](#2-support)
3. [What it looks like](#3-what-it-looks-like)
4. [What it does](#4-what-it-does)
5. [Getting started](#5-getting-started)
6. [Bank sync and single sign-on](#6-bank-sync-and-single-sign-on)
7. [How AI is used here](#7-how-ai-is-used-here)

<br>

<p><a id="1-download" href="#1-download"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/1-download-dark.svg"><img src=".github/assets/sections/1-download.svg" alt="1. Download" width="100%"></picture></a></p>

<!-- download-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/group-server-dark.svg"><img src=".github/assets/sections/group-server.svg" alt="Server" width="100%"></picture>
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(-23.082,-20.153,888.064,285.606))" alt="In Unraid&#x27;s Community Applications soon" width="168.773" height="54.278">
  <a href="https://mos-official.net/apps.html?search=Securo"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(890.918,-20.153,888.064,285.606))" alt="Install from the MOS Hub" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/zimaos-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(1804.918,-20.153,888.064,285.606))" alt="Install from the ZimaOS and CasaOS store" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/umbrel-apps#install"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(2718.918,-20.153,888.064,285.606))" alt="Install from the umbrelOS community app store" width="168.773" height="54.278"></a>
  <br>
  <a href="https://github.com/junkerderprovinz/truenas-apps#securo"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(3632.918,-20.153,888.064,285.606))" alt="Install on TrueNAS with a ready-made YAML file" width="168.773" height="54.278"></a>
  <a href="#proxmox-ve"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(4546.918,-20.153,888.064,285.606))" alt="Run it on Proxmox VE" width="168.773" height="54.278"></a>
  <a href="#synology"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(5460.918,-20.153,888.064,285.606))" alt="Run it on a Synology NAS" width="168.773" height="54.278"></a>
  <a href="#qnap"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(6374.918,-20.153,888.064,285.606))" alt="Run it on a QNAP NAS" width="168.773" height="54.278"></a>
  <br>
  <a href="#ugreen"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(7288.918,-20.153,888.064,285.606))" alt="Run it on a UGREEN NAS" width="168.773" height="54.278"></a>
  <a href="https://raw.githubusercontent.com/junkerderprovinz/securo/main/compose.yaml"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(8202.918,-20.153,888.064,285.606))" alt="Download the docker-compose file" width="168.773" height="54.278"></a>
  <a href="https://github.com/junkerderprovinz/securo/releases/latest"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(9116.918,-20.153,888.064,285.606))" alt="Download the source archive" width="168.773" height="54.278"></a>
</p>
<!-- /download-buttons -->

<br>

<p><a id="2-support" href="#2-support"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/2-support-dark.svg"><img src=".github/assets/sections/2-support.svg" alt="2. Support" width="100%"></picture></a></p>

<p align="center">
A one-knight job: I build it, keep it running, work through the issues and add what people ask for, until nothing is missing. It is free, with no accounts, no telemetry, no ads and no paid tier. No asterisk anywhere. Nothing readable ever leaves your own walls. Forged on evenings and weekends, with heart and stubbornness.
</p>

<p align="center">
If it has earned a place on your server or computer, toss a coin to your knight: it helps cover the costs and keeps the project alive. It also makes this knight's heart beat a little faster. Three ways below, whichever suits you.
</p>

<!-- give-buttons: written by scripts/gen_download_buttons.py -->
<p align="center">
  <a href="https://buymeacoffee.com/junkerderprovinz"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(10030.918,-20.153,888.064,285.606))" alt="Buy me a coffee" width="168.773" height="54.278"></a>
  <a href="https://www.paypal.com/donate/?hosted_button_id=76FVV52TKXTUS"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(10944.918,-20.153,888.064,285.606))" alt="PayPal" width="168.773" height="54.278"></a>
  <a href="https://junkerderprovinz.github.io/junkerderprovinz/"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/download-buttons/buttons.svg?v=22af67582cea#svgView(viewBox(11858.918,-20.153,888.064,285.606))" alt="Donate with crypto" width="168.773" height="54.278"></a>
</p>
<!-- /give-buttons -->

<br>

<p><a id="3-what-it-looks-like" href="#3-what-it-looks-like"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/3-what-it-looks-like-dark.svg"><img src=".github/assets/sections/3-what-it-looks-like.svg" alt="3. What it looks like" width="100%"></picture></a></p>

The accounts and amounts in these pictures are made up.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/screenshots/securo-1.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/screenshots/securo-1-light.png" alt="The Securo dashboard for December 2026 with the available balance, income, expenses, spending by category and a balance chart" width="100%"></picture></p>

### Your finances, your server

See what you have, what came in and where it went this month. Budgets show how much is left in each category.

<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/screenshots/securo-2.png"><img src="https://raw.githubusercontent.com/junkerderprovinz/securo/main/.github/assets/screenshots/securo-2-light.png" alt="The transaction list of Securo for December 2026 with date, description, category, account and amount" width="100%"></picture></p>

### Every cent, in its place

Each booking gets a category and an account, by hand or by your own rules. Search and filters find the one you are looking for.

<br>

<p><a id="4-what-it-does" href="#4-what-it-does"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/4-what-it-does-dark.svg"><img src=".github/assets/sections/4-what-it-does.svg" alt="4. What it does" width="100%"></picture></a></p>

[Securo](https://github.com/securo-finance/securo) is a self-hosted finance manager: accounts, transactions, budgets, goals, assets and reports, with imports from OFX, QIF, CAMT and CSV and optional bank sync. Upstream ships it as six containers in a compose file. This image puts them into one, built from the official backend and frontend images:

- **Your own databases first.** By default Securo connects to the PostgreSQL and Redis containers you already have on Unraid. On the first start it creates its database and enables pgvector there.
- **Or everything built in.** Set **Built-in PostgreSQL** and **Built-in Redis** to `true`, and both run inside the container, listen only on `127.0.0.1` and keep their data in your appdata folder.
- **A secret key on the first start.** It is generated and kept in `secrets.env`, so nobody has to invent one.
- **One port.** nginx serves the web app and passes `/api/` to the backend. The Celery worker and scheduler run next to it, so bank syncs, recurring transactions and price updates work without extra containers.
- **A clear stop instead of a crash loop.** A missing database host, a wrong password or a PostgreSQL without pgvector ends in one line that says what to change.
- **Upstream unchanged.** The backend and the web app are the official images of the same version, and the settings from upstream's `.env.example` work as variables.

<br>

<p><a id="5-getting-started" href="#5-getting-started"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/5-getting-started-dark.svg"><img src=".github/assets/sections/5-getting-started.svg" alt="5. Getting started" width="100%"></picture></a></p>

1. Install **Securo** from Community Applications.
2. Pick your databases:
   - **PostgreSQL already running?** Enter its host, user and password. The server needs **pgvector**: `pgvector/pgvector:pg16` and the PostgreSQL image Immich uses both have it, the plain `postgres` image does not. If the user may create databases, Securo creates `securo` on the first start; otherwise create it yourself and run `CREATE EXTENSION vector;` in it as a superuser.
   - **Redis already running?** Enter its host, and its password if it has one. If other apps use database `0` on it, give Securo a number of its own under **Redis database**.
   - **Neither?** Set **Built-in PostgreSQL** and **Built-in Redis** to `true` and leave the host fields empty.
3. Set **App address** to the address you open Securo on, such as `http://192.168.1.10:3000` or `https://securo.example.com`. Bank sync and single sign-on send you back there.
4. Start the container. The first start creates the tables, which takes under a minute. It is ready when the log says `SECURO IS READY`.
5. Open the web app and create your account. To keep strangers from signing up, set **Registration** to `false` afterwards.

With `docker run`:

```bash
docker run -d --name securo \
  -p 3000:8080 \
  -v /mnt/user/appdata/securo:/data \
  -e FRONTEND_URL=http://192.168.1.10:3000 \
  -e BUILTIN_POSTGRES=true \
  -e BUILTIN_REDIS=true \
  junkerderprovinz/securo:latest
```

A few things worth knowing:

- **Passkeys need HTTPS on a domain.** Browsers refuse them on `http://192.168.1.10:3000`. Put Securo behind your reverse proxy with a certificate, or skip passkeys and use a password with two-factor codes.
- **Behind a reverse proxy,** set **Trusted proxies** to `2`, so the login rate limit counts each visitor on its own instead of all of them as your proxy.
- **Backups:** with the built-in database, stop the container and copy the appdata folder. With your own PostgreSQL, back up the `securo` database the way you back up the others. The backups Securo makes itself go to `backups` in the appdata folder, so they outlast a recreated container. The app still says they only last with `BACKUP_HOST_PATH` set. With this image you can ignore that.

### Other Docker hosts

[compose.yaml](compose.yaml) runs Securo on any Linux server with Docker. Put it in a folder of its own and start it with `docker compose up -d`. The folders are created next to the file.

- **Synology:** see [Synology](#synology) below.
- **QNAP:** see [QNAP](#qnap) below.
- **UGREEN:** see [UGREEN](#ugreen) below.
- **Proxmox:** see [Proxmox VE](#proxmox-ve) below.
- **MOS:** install Securo from the [MOS Hub](https://mos-official.net/apps.html?search=Securo).
- **ZimaOS and CasaOS:** add the [community store](https://github.com/junkerderprovinz/zimaos-apps#install) and install Securo from it.
- **umbrelOS:** add the [community app store](https://github.com/junkerderprovinz/umbrel-apps#install) and install Securo from it.

### Proxmox VE

Securo runs on Proxmox VE 9.2 from its image, tested there. Proxmox 9.1 and newer turn the container image into a container of its own. Without the Docker layer, Securo needs less memory and disk, and Proxmox backs it up together with its container. Its data stays in folders under `/srv/securo` on the host. Proxmox still calls this a technology preview.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/junkerderprovinz/proxmox-apps/main/image.sh) install securo
```

To update, run the same line with `update` in place of `install`. It replaces the container and keeps the folders and the address.

Docker works just as well, nothing is wrong with it. Create a container with Docker using the Community Scripts and start the compose file in it, as under [Other Docker hosts](#other-docker-hosts):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

For a virtual machine instead, take `vm/docker-vm.sh` from the same place.

### Synology

In Container Manager (DSM 7.2 or newer), open **Project** and click **Create**. Pick a folder for Securo and upload [compose.yaml](compose.yaml). Container Manager does not create missing folders, so create the ones the file names under `volumes` in File Station first.

### QNAP

In Container Station, open **Applications** and click **Create**. Paste [compose.yaml](compose.yaml) and point the folders under `volumes` at a share, for example `/share/Container/securo`.

### UGREEN

In the Docker app of UGOS Pro, open **Project** and click **Create**. Pick a folder for Securo and paste [compose.yaml](compose.yaml).

On its first start the container takes over the folders under `volumes`. Set `PUID` and `PGID` to your own user's IDs so the files stay yours and you can still open them over the network. `id` over SSH shows them, and the first user on a Synology is usually 1026 in group 100.

<sub>The Synology logo is a trademark of Synology Inc. and the QNAP logo a trademark of QNAP Systems, Inc., both registered in Taiwan and other regions.</sub>

<br>

<p><a id="6-bank-sync-and-single-sign-on" href="#6-bank-sync-and-single-sign-on"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/6-bank-sync-and-single-sign-on-dark.svg"><img src=".github/assets/sections/6-bank-sync-and-single-sign-on.svg" alt="6. Bank sync and single sign-on" width="100%"></picture></a></p>

All of this stays off until you fill in the fields. Each provider switches itself on once its credentials are present.

| Feature | What to set | Where you get it |
|---|---|---|
| European banks (PSD2) | **Enable Banking app ID**, and the private key as `enable_banking_private.pem` in the `secrets` folder of your appdata | Create a production application at [enablebanking.com](https://enablebanking.com). Its redirect URL is your **App address** followed by `/oauth/callback`, which needs https |
| US and other banks | **SimpleFIN** set to `true` | A setup token from the [SimpleFIN Bridge](https://bridge.simplefin.org/), pasted into Securo under Accounts |
| Brazilian banks | **Pluggy client ID** and **Pluggy client secret** | [dashboard.pluggy.ai](https://dashboard.pluggy.ai) |
| Single sign-on | **OIDC** set to `true`, plus discovery URL, client ID and secret | Your provider, such as Authentik or Pocket ID. The redirect URI is your **App address** followed by `/api/auth/oidc/callback` |
| AI assistant | **AI agents** set to `true`, then an AI provider under Agents in Securo | A local model through [Ollama](https://ollama.com) (its address, such as `http://192.168.x.x:11434`), or a key from OpenAI, Anthropic or any OpenAI-compatible service. The MCP server the agents use runs inside the container |

Every other setting from upstream's [`.env.example`](https://github.com/securo-finance/securo/blob/main/.env.example) works as a container variable with the same name, so `PLUGINS_ENABLED=true` opens the plugin catalog. Plugins with code need upstream's plugin runner, which is not part of this image yet.

<br>

<p><a id="7-how-ai-is-used-here" href="#7-how-ai-is-used-here"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/sections/7-how-ai-is-used-here-dark.svg"><img src=".github/assets/sections/7-how-ai-is-used-here.svg" alt="7. How AI is used here" width="100%"></picture></a></p>

One knight builds this, and AI is one of the tools I work with, the same way I work with an editor or a compiler. It helps me write code and documentation and it checks my work, and that saves me a good many evenings. It does not make the decisions, though. I read and understand everything before it ships, and if something here breaks, that is on me and not on the tool.

You do not have to take my word for it. The code is open and every release note is written by hand. The issue tracker shows how problems actually get handled, including the ones I got wrong the first time. If you find something that is not right, open an issue and I will look at it.

<br>

Questions, bugs, ideas or feature requests? Please [open a GitHub issue](https://github.com/junkerderprovinz/securo/issues). Problems with Securo itself, the app rather than the container, are best reported [upstream](https://github.com/securo-finance/securo/issues).

<br>

<sub>Securo is developed by the Securo project and released under AGPL-3.0. This is an independent packaging for Unraid and is not affiliated with the Securo project.</sub>
