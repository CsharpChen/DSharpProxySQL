# DSharpProxySQL — 1Panel Local App Repository

This repository hosts the [1Panel](https://1panel.cn/) app-store package for SharpProxySQL in the local-app format, following the 1Panel v2 app layout: `data.yml` metadata + version directory + `docker-compose.yml` template.

Repository: https://github.com/CsharpChen/DSharpProxySQL

---

## Included Apps

| App | Description | Image | Arch |
| --- | --- | --- | --- |
| `sharpproxysql` | High-availability MySQL proxy with a web console: read/write splitting, replication wizard, automatic failover and failback, SQL auditing | `docker.1ms.run/csharpchen/sharpproxysql:latest` | amd64 |

---

## Directory Layout

```
.
├── apps/
│   └── sharpproxysql/
│       ├── data.yml                 # App metadata (name, category, localized descriptions)
│       ├── logo.png                 # App icon (600x600)
│       ├── README.md                # Store-facing introduction (Chinese)
│       ├── README_en.md             # Store-facing introduction (English)
│       └── latest/
│           ├── data.yml             # Install form fields (ports, credentials, etc.)
│           └── docker-compose.yml   # Container orchestration template
└── init.sh                          # One-shot deploy to the 1Panel local app directory
```

---

## Install into 1Panel

Prerequisites: 1Panel is installed and the server can pull images from the `docker.1ms.run` mirror.

**Option 1: One-shot script (recommended, run on the server)**

```bash
git clone https://github.com/CsharpChen/DSharpProxySQL.git
cd DSharpProxySQL
sudo bash init.sh
```

Then open the 1Panel console → "App Store" → local apps category, where SharpProxySQL can be installed. Re-running the script removes the old package before copying, which also serves as an update path.

---

## App Parameters

Editable in the install form; defaults below.

### Ports

| Variable | Default | Description |
| --- | --- | --- |
| `PANEL_APP_PORT_HTTP` | `5080` | Web console and REST API (HTTP) |
| `PANEL_APP_PORT_PROXY` | `33060` | MySQL proxy port used by applications |

### Volumes

| Host Directory | Container Path | Content |
| --- | --- | --- |
| `./data` | `/app/data` | SQLite configuration database, migration backups, instance lock |
| `./secrets` | `/app/secrets` | AES master key, JWT key, initial admin password file |
| `./logs` | `/app/logs` | Rolling logs (7-day retention) |

> Host directories are created automatically by 1Panel/Docker next to the app install directory (`/opt/1panel/apps/sharpproxysql/sharpproxysql/`). Nothing needs to be pre-created.

### Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `SPS_ADMIN_USERNAME` | `admin` | Console administrator username |
| `SPS_ADMIN_PASSWORD` | `admin123` | Console administrator password; change it right after the first login |
| `SPS_Jwt__SigningKey` | empty | JWT signing key (≥32 bytes). Leave empty to auto-generate and persist to `secrets/jwt.key` on first start |
| `TZ` | `Asia/Shanghai` | Container time zone |

---

## Image Publishing

The image is built and pushed with the `dotnet publish` container target, independent of this repository:

```bash
dotnet publish /t:PublishContainer --os linux --arch x64 \
  -p ContainerRegistry=docker.io \
  -p ContainerRepository=csharpchen/sharpproxysql
```

- The store template uses the mirror `docker.1ms.run/csharpchen/sharpproxysql:latest` (same image as Docker Hub). If the server can reach Docker Hub directly, change the image in `latest/docker-compose.yml` to `docker.io/csharpchen/sharpproxysql:latest`.
- Only the `linux/amd64` image is provided.
- After pushing a new image, recreate the app container from 1Panel; the data volumes are preserved.

---

## Versioning

- The `latest/` directory maps to the `:latest` image tag and is the only install version today.
- To offer multiple versions side by side, copy `latest/` to a versioned directory (e.g. `1.0.0/`) and keep both `data.yml` files in sync; 1Panel lists available versions by directory.

---

## Notes

1. **`user: root`**: images produced by `dotnet publish /t:PublishContainer` run as the non-root `app` user by default, while 1Panel-created mount directories are owned by root. Without this setting the app cannot write to `data/secrets/logs` and fails at startup.
2. **Proxy port**: the in-container proxy port is fixed at `33060`. If you change it under "System Settings" in the console, update the port mapping in `docker-compose.yml` and recreate the container accordingly.
3. **First login**: default credentials are `admin / admin123`. Change the password immediately after signing in.
4. **Backup**: back up `data/` and `secrets/` before upgrades or migrations. Losing the master key in `secrets/` makes the encrypted connection passwords unrecoverable.
