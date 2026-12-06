<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://gethomepage.dev/assets/banner_dark@2x.webp">
    <source media="(prefers-color-scheme: light)" srcset="https://gethomepage.dev/assets/banner_light@2x.webp">
    <img src="https://gethomepage.dev/assets/banner_light@2x.webp" width="360" alt="Homepage logo">
  </picture>
</p>
<p align="center">
  Homepage is a modern, fully static, fast, and secure application dashboard.<br>
  <a href="https://gethomepage.dev/">https://gethomepage.dev/</a>
</p>

# Homepage Installation and Configuration on a QNAP NAS

This tutorial outlines the installation of [Homepage](https://gethomepage.dev/) on a QNAP TS-433, running in [Container Station](https://www.qnap.com/en-us/software/container-station) as a Docker Compose application. The dashboard is a single page for the services already running on the LAN: both Pi-holes, [Jellyfin](https://github.com/Aaron-Myers011/jellyfin-qnap), a link to the NAS admin page, [Uptime Kuma](https://github.com/Aaron-Myers011/uptime-kuma-qnap), and [What's Up Docker](https://github.com/Aaron-Myers011/wud-qnap), plus CPU and memory use and a clock.

Commands and settings below follow the official Homepage and QNAP Container Station documentation. Replace placeholders such as `<NAS_IP>`, `<PI_IP>`, `<Your/Timezone>`, and the key fields with values from your own network. The ready-to-paste Compose file is [docker-compose.yml](docker-compose.yml). The dashboard layout is in [config/](config/).

This sits alongside [Backup Pi-hole on a QNAP NAS](https://github.com/Aaron-Myers011/pihole-backup-qnap), [Uptime Kuma on a QNAP NAS](https://github.com/Aaron-Myers011/uptime-kuma-qnap), [Automatic Raspberry Pi backups to a NAS](https://github.com/Aaron-Myers011/pi-backup-to-nas), and [What's Up Docker on a QNAP NAS](https://github.com/Aaron-Myers011/wud-qnap).

## Overview

To set up Homepage on the NAS, you will need to do the following:

1. Create `/share/Container/homepage/config` and upload the four YAML files from [config/](config/). If File Station reports files with the same name, choose **Overwrite**.
2. Get the keys: a Pi-hole v6 app password on the Pi, another on the NAS Pi-hole, a Jellyfin API key, and (once What's Up Docker is running) a WUD personal API token. Keep the keys out of the config files.
3. In Uptime Kuma, create a status page named `Home` with the slug `home`, add your monitors, and click **Save**.
4. Create a Container Station **Application** from the Docker Compose YAML, using host networking, and paste the keys into the environment variables.
5. Open `http://<NAS_IP>:3000` and confirm the tiles show live data.

## Hardware and network

- **Hardware:** QNAP TS-433, a four-bay NAS with a 64-bit ARM Cortex-A55 quad-core 2.0 GHz CPU and 4 GB of RAM, running QTS with Container Station already installed. Official `ghcr.io/gethomepage/homepage:latest` is a multi-arch image and includes **linux/arm64**.
- **Network:** This guide uses `<NAS_IP>` for the NAS and `<PI_IP>` for the Raspberry Pi. Give both a reserved or static IPv4 address if your router allows it.
- **Port:** 3000 was free on this NAS. Homepage uses host networking, not a published port on the default bridge. A first attempt on the bridge could not reach Uptime Kuma at `http://<NAS_IP>:3001` (`ETIMEDOUT`). Host networking puts Homepage on the same stack as QTS, so the widgets can reach the other services on the NAS and the Pi.

Do not add a `ports:` list when `network_mode: host` is set. Official Docker docs note that port mappings are ignored (and can confuse things) in that mode.

## What you need

- A QNAP TS-433 (or another QNAP NAS that can run Container Station), already on a current QTS release
- Pi-hole v6 on a Raspberry Pi, and the [backup Pi-hole](https://github.com/Aaron-Myers011/pihole-backup-qnap) on the NAS
- [Jellyfin](https://github.com/Aaron-Myers011/jellyfin-qnap) on the NAS (optional, but used for the media tile)
- [Uptime Kuma](https://github.com/Aaron-Myers011/uptime-kuma-qnap) on the NAS, with monitors already added
- [What's Up Docker](https://github.com/Aaron-Myers011/wud-qnap) on the NAS (optional, but used for the container-updates tile)
- A computer on the same LAN, used to create the application and finish setup
- A password manager for the API keys and app passwords

## Create the config folder and upload the files

Container Station's usual share is `/share/Container`. Create the config directory in File Station or over SSH:

```bash
mkdir -p /share/Container/homepage/config
```

Then, in File Station, open `/Container/homepage/config` and upload these four files from [config/](config/):

- `services.yaml` — the tiles and their widgets
- `settings.yaml` — title, theme, and layout
- `widgets.yaml` — CPU, memory, and the clock
- `bookmarks.yaml` — a simple links row

Upload these before you create the application, if you can. If Homepage has already been started once, it writes default versions of the same filenames into that folder. File Station will then ask how to handle files with the same name. Choose **Overwrite**. You do not need to set that as the default action.

<!-- screenshot: File Station dialog for files with the same name, Overwrite selected -->

The keys do not go in these files. The widgets reference them as `{{HOMEPAGE_VAR_...}}`, and the real values live only in the Compose environment in Container Station.

## Get the keys

Homepage uses these to pull live stats for the tiles. Keep each one in a password manager.

### Pi-hole app passwords

Pi-hole v6 needs an **app password**, not your regular web login (and not a 2FA TOTP). Official API docs: one application password can be generated on the settings page, and it is shown only once.

On each Pi-hole (primary at `http://<PI_IP>/admin/`, then the replica at `http://<NAS_IP>:8081/admin/`):

1. Log in with the web password.
2. Open **Settings > Web Interface / API**.
3. If the control is hidden, switch the page from Basic to **Expert** (top right).
4. Click **Configure app password**, copy the password, and click **Enable**.
5. Save it in your password manager.

<!-- screenshot: Settings > Web Interface / API, app password control, with the secret cropped -->

If you already created app passwords for [nebula-sync](https://github.com/Aaron-Myers011/pihole-backup-qnap), reuse those. A new password only replaces the old one, so creating a replacement will log other apps out until you update them too. If you do replace one, stop the nebula-sync application in Container Station, use **Edit > Recreate**, put the new password in the URL for that Pi-hole, and start it again.

### Jellyfin API key

1. Open `http://<NAS_IP>:8096`.
2. Go to **Dashboard**, then **API Keys**.
3. Click **+**, name the key `homepage`, and copy it.
4. Save it in your password manager.

<!-- screenshot: Jellyfin API Keys page, with the key cropped -->

### What's Up Docker token

The What's Up Docker tile needs a **personal API token**, not the WUD admin password. Create that token after WUD is running, as described in the [What's Up Docker guide](https://github.com/Aaron-Myers011/wud-qnap).

1. In WUD, open **My Profile**, then **Personal API Tokens**, and create a token.
2. Save it in your password manager.
3. Put it in `HOMEPAGE_VAR_WUD_KEY` in the Homepage Compose environment.

The widget `key` is a bearer token and takes precedence over a username and password. The tile shows **Monitoring** and **Updates**. On this setup, that read 6 watched and 0 updates.

<!-- screenshot: WUD Personal API Tokens page, with the token cropped -->

## Create the Uptime Kuma status page

Homepage's Uptime Kuma widget reads a **status page**, not the main dashboard. The slug in `services.yaml` is `home`.

1. In Uptime Kuma, go to **Status Pages**, then **New Status Page**.
2. Name it `Home` and set the slug to `home`.
3. On the next screen, pick each monitor from the **Add a monitor** dropdown.
4. Click **Save**.

<!-- screenshot: Uptime Kuma status page editor with monitors added, addresses cropped -->

If you stay in edit mode, Homepage can show the page as empty (0 up and 0 down). Save, then give it a minute; Homepage caches tiles briefly.

If you already made a status page with a different slug, either change that slug to `home` or edit `slug:` in `services.yaml` to match.

## Create the application from YAML

This is the same path used for Jellyfin, the backup Pi-hole, and Uptime Kuma: an **Application** from YAML, not the single-container click-through form.

1. Open **Container Station** on the NAS.
2. Open **Applications** and click **Create**.
3. Set the application name to `homepage`. Names may be 1–32 characters and can include lowercase letters, numbers, hyphens, and underscores.
4. Paste the YAML from the next section (or from [docker-compose.yml](docker-compose.yml)).
5. In the Container Station editor only, replace:
   - `<Your/Timezone>` with an [IANA time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) in `Area/Location` form, for example `America/Phoenix`
   - `<NAS_IP>` in `HOMEPAGE_ALLOWED_HOSTS` with the NAS LAN address, keeping the `:3000`
   - `paste-pi-app-password-here`, `paste-nas-app-password-here`, `paste-jellyfin-key-here`, and `paste-wud-token-here` with the keys, with no `<` or `>` around the values
6. Click **Validate** so Container Station can highlight formatting errors.
7. Click **Create** and wait for the image to pull.
8. Confirm the application shows as **running**, with container `homepage`.

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    network_mode: host
    environment:
      TZ: '<Your/Timezone>'
      HOMEPAGE_ALLOWED_HOSTS: '<NAS_IP>:3000'
      HOMEPAGE_VAR_PIHOLE_PI_KEY: 'paste-pi-app-password-here'
      HOMEPAGE_VAR_PIHOLE_NAS_KEY: 'paste-nas-app-password-here'
      HOMEPAGE_VAR_JELLYFIN_KEY: 'paste-jellyfin-key-here'
      HOMEPAGE_VAR_WUD_KEY: 'paste-wud-token-here'
    volumes:
      - /share/Container/homepage/config:/app/config
```

<!-- screenshot: Container Station YAML editor, with keys and addresses cropped -->

If Validate complains about a missing Compose version, add `version: "3.8"` as the first line and Validate again. The other working applications on this NAS do not use a version key, so try without it first.

Do not add a `ports:` list. With `network_mode: host`, the UI is already on port 3000 of the NAS.

What each line is doing:

- **`image: ghcr.io/gethomepage/homepage:latest`** tracks the current stable line. Pin a version tag later if you want slower, more predictable upgrades.
- **`container_name: homepage`** gives the container a fixed name in Container Station and in Docker.
- **`network_mode: host`** puts Homepage on the NAS network stack, so widgets can reach Uptime Kuma, both Pi-holes, and Jellyfin by their LAN addresses. See [Troubleshooting](#uptime-kuma-tile-times-out-etimedout).
- **`TZ: '<Your/Timezone>'`** keeps the clock widget aligned with the rest of the household.
- **`HOMEPAGE_ALLOWED_HOSTS: '<NAS_IP>:3000'`** is required, as of Homepage v1.0, for any host other than `localhost`. Use the NAS address and port exactly as you type them in the browser. If you add more hosts, make the list comma-separated with no spaces.
- **`HOMEPAGE_VAR_*`** are the keys (two Pi-hole app passwords, the Jellyfin API key, and the What's Up Docker token). Homepage replaces `{{HOMEPAGE_VAR_...}}` in any config file with these values, so the keys stay out of the YAML on the share.
- **`/share/Container/homepage/config:/app/config`** is the layout you uploaded. If you remove and recreate the application later, this path is reused and the tiles stay put.
- **`restart: unless-stopped`** starts the container again after a reboot or a crash, unless you have stopped it yourself.

### Editing the application later

To change the YAML, stop the application first, then open it in Container Station and use the menu next to **Edit**, then **Recreate**. Update the YAML, then click **Update**. The config volume on the share survives a recreate. Recreate is also what you need after changing environment variables; a plain restart keeps the old values.

After changing only the YAML files in `/share/Container/homepage/config`, restart the application so Homepage reloads them.

Once the application shows as running, the dashboard should be reachable at:

```text
http://<NAS_IP>:3000
```

<!-- screenshot: finished Homepage dashboard, with addresses cropped -->

On this setup, both Pi-holes, Jellyfin, and the system stats came up live after the keys were pasted without angle brackets, Jellyfin was set to `version: 2`, and Homepage was moved to host networking. The Uptime Kuma tile filled in after the `home` status page was saved with all of the monitors on it.

## How the config is laid out

The files in [config/](config/) are ordinary Homepage YAML. Change the title in `settings.yaml` if you want something other than `Home`. Add or remove tiles in `services.yaml` the same way.

`services.yaml` is grouped into three rows:

- **DNS** — primary Pi-hole on the Pi, and the backup on the NAS. Both widgets use `type: pihole` and `version: 6`, which is required for the v6 API. The primary URL has no port; the backup admin UI is on `8081`.
- **Media** — Jellyfin, with `version: 2`, `enableBlocks`, and `enableNowPlaying`, plus a simple link to the QTS admin page on port `8080`. Newer Jellyfin releases (10.12 and later) reject the older `/emby` API path; `version: 2` is what fixes that 404.
- **Monitoring** — Uptime Kuma, with `slug: home`, and [What's Up Docker](https://github.com/Aaron-Myers011/wud-qnap), whose widget uses a personal API token as `key` and shows how many containers are watched and how many have updates.

The keys in those widgets look like this:

```yaml
key: "{{HOMEPAGE_VAR_PIHOLE_PI_KEY}}"
```

Environment variables must start with `HOMEPAGE_VAR_` (or `HOMEPAGE_FILE_`). The value of `HOMEPAGE_VAR_PIHOLE_PI_KEY` in Compose replaces `{{HOMEPAGE_VAR_PIHOLE_PI_KEY}}` in any config file.

`widgets.yaml` adds a CPU and memory readout and a clock. With host networking, the resource widgets report the NAS itself, which is the useful number here.

`bookmarks.yaml` is a single GitHub link. Add whatever else you want in that list.

## Security notes

- Use strong, unique app passwords and API keys, ideally generated by a password manager.
- Keep the keys in the Compose environment in Container Station, not in the config files you might copy elsewhere. Do not commit real keys.
- The UI is published on the LAN at port 3000. Do not forward that port from the WAN. If you need the dashboard away from home, reach it through an existing tailnet or subnet route rather than opening the NAS to the internet.
- Replacing a Pi-hole app password logs out anything still using the old one, including nebula-sync. Update those applications in the same change, or reuse the password you already saved.

## Troubleshooting

### The tiles show API errors, or Pi-hole returns 401

- Check the homepage container logs in Container Station. If you see `%3C` and `%3E` in a request URL, the `<` and `>` characters were left around a key. Each key should be just the bare value inside the quotes, for example `HOMEPAGE_VAR_JELLYFIN_KEY: 'your-key-here'`.
- A Pi-hole 401 "failed to login" is often the same problem: the widget is sending the placeholder, including the brackets, instead of the app password.
- Confirm you used the app password, not the web login, and that `version: 6` is set on both Pi-hole widgets.
- After fixing the Compose environment, stop the app, **Recreate**, and start it again. A plain restart will not pick up new environment values.

### The Jellyfin tile returns 404

- A 404 on a path under `/emby` means Homepage is using the older API. Add `version: 2` under the Jellyfin widget, lined up with `type:`, then restart the application.
- Confirm the API key is still present under **Dashboard > API Keys**, and that it was pasted without angle brackets.

### The Uptime Kuma tile times out (`ETIMEDOUT`)

- On this NAS, Homepage on the default Docker bridge could not reach Kuma at `http://<NAS_IP>:3001`. Putting Homepage on `network_mode: host`, and removing the `ports:` list, fixed it.
- Confirm Kuma itself is running at `http://<NAS_IP>:3001` from a browser on the LAN.

### The Kuma tile says "Status Page Not Found"

- Homepage is looking for a status page whose slug is `home`. Create that page in Uptime Kuma, or change `slug:` in `services.yaml` to match the slug you already have.
- The slug is the URL piece, not just the display name. A page named `Home` still needs the slug set to `home`.

### The Kuma tile shows 0 up and 0 down

- The status page exists, but it does not have any monitors on it yet, or the page was left in edit mode. Open the page, add each monitor, and click **Save**.
- Give it a minute, then refresh. Homepage caches tiles briefly, so a save can take a short while to show up.

### The web UI does not load, or the logs mention host validation

- Confirm the application is running in Container Station and that you are using `http://<NAS_IP>:3000`.
- `HOMEPAGE_ALLOWED_HOSTS` must include the host and port exactly as they appear in the browser and in the Homepage logs, for example `<NAS_IP>:3000`. After changing it, Recreate the application.
- Check that nothing else on the NAS already bound 3000 before you created the app. On this NAS, 3000 was free.
- After a major QTS update, applications can be left stopped even with `restart: unless-stopped`. Start `homepage` once in Container Station.

### The What's Up Docker tile shows an API error

- Confirm you created a personal API token in WUD under **My Profile > Personal API Tokens**, and that it is in `HOMEPAGE_VAR_WUD_KEY` with no `<` or `>` around it.
- The widget URL must be `http://<NAS_IP>:3002`. WUD is published on 3002 because Homepage already holds port 3000.
- After adding the environment variable, Recreate Homepage. Details are in the [What's Up Docker guide](https://github.com/Aaron-Myers011/wud-qnap).

### A tile is stale after a config change

- Restart the application after editing files in `/share/Container/homepage/config`.
- Homepage caches widget data for a short time. Wait a minute and refresh before assuming a fix did not work.

## What I learned

- The keys belong in Compose as `HOMEPAGE_VAR_*` values, not in `services.yaml`. That keeps secrets out of the files on the share.
- Leaving the `<` `>` placeholders around a key is an easy typo. Those characters show up in the logs as `%3C` and `%3E`, and Pi-hole answers with 401.
- Jellyfin 10.12 and newer need `version: 2` on the widget. Without it, Homepage calls `/emby` and gets a 404.
- A Homepage container on the default bridge could not reach Uptime Kuma's published port on the NAS address. `network_mode: host`, with no `ports:` list, was the fix.
- The Kuma widget reads a status page. A missing slug is "Status Page Not Found"; a page that was never saved with monitors on it reads 0 up and 0 down.
- Homepage caches tiles for a short time, so a fix can look like it failed if you refresh immediately.

## Future ideas

- **Pin an image tag.** Switching from `latest` to a specific Homepage version would make upgrades a deliberate YAML change.
- **A copy of `/share/Container/homepage/config`.** That folder is the layout. A periodic copy next to the [Pi backups](https://github.com/Aaron-Myers011/pi-backup-to-nas) would make a NAS rebuild less painful. The keys would still need to be restored in Container Station.
- **More tiles or bookmarks**, if you add services later.
- **HTTPS or a reverse proxy**, if you later want a TLS hostname in front of the dashboard. `HOMEPAGE_ALLOWED_HOSTS` would need that hostname as well.

## References

- [Homepage](https://gethomepage.dev/)
- [Homepage Docker installation](https://gethomepage.dev/installation/docker/)
- [Homepage installation, including `HOMEPAGE_ALLOWED_HOSTS`](https://gethomepage.dev/installation/#homepage_allowed_hosts)
- [Homepage environment secrets (`HOMEPAGE_VAR_` / `HOMEPAGE_FILE_`)](https://gethomepage.dev/installation/docker/#using-environment-secrets)
- [Pi-hole widget](https://gethomepage.dev/widgets/services/pihole/)
- [Jellyfin widget](https://gethomepage.dev/widgets/services/jellyfin/)
- [Uptime Kuma widget](https://gethomepage.dev/widgets/services/uptimekuma/)
- [What's Up Docker widget](https://gethomepage.dev/widgets/services/whatsupdocker/)
- [How to use Container Station 3](https://www.qnap.com/en-us/how-to/tutorial/article/how-to-use-container-station-3)
- [QNAP TS-433](https://www.qnap.com/en-us/product/ts-433)
- [Backup Pi-hole on a QNAP NAS](https://github.com/Aaron-Myers011/pihole-backup-qnap)
- [Uptime Kuma on a QNAP NAS](https://github.com/Aaron-Myers011/uptime-kuma-qnap)
- [What's Up Docker on a QNAP NAS](https://github.com/Aaron-Myers011/wud-qnap)
- [Automatic Raspberry Pi backups to a NAS](https://github.com/Aaron-Myers011/pi-backup-to-nas)
- [Jellyfin on a QNAP NAS](https://github.com/Aaron-Myers011/jellyfin-qnap)
- [Pi-hole on a Raspberry Pi](https://github.com/Aaron-Myers011/Pi-Hole)
