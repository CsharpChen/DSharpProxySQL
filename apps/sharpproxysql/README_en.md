# SharpProxySQL Introduction

**SharpProxySQL** is a MySQL high-availability proxy with a built-in web console. A single process serves both the control plane (REST API + web UI) and a MySQL-protocol proxy, sitting between your applications and a MySQL primary/replica topology to provide read/write splitting and automated failure handling.

## Key Features

### Read/Write Splitting and Query Routing

Writes are routed to the primary and read-only queries to replicas using built-in rules. Per-project custom rules and a routing test tool are also available.

### Replication Wizard

Set up replicas entirely from the web UI: join replicas, create the replication account, and start replication. Monitor replication status, lag, and errors in real time, with one-click restart or error-skip.

### Automatic Failover

Continuous primary health checks promote a replica automatically when the primary fails, with cooldown and split-brain protections. A recovered old primary rejoins automatically (fencing, GTID validation, replication rebuild) and traffic fails back once it has caught up and is stable.

### Proxy Accounts and Access Control

Each project manages its own proxy accounts and target connections. Proxy failures return standard MySQL error codes, so applications need little or no change.

### SQL Auditing

An asynchronous audit queue persists statements, latency, and slow queries, with automatic cleanup based on the retention period.

### Secure Storage

Connection passwords and console credentials are encrypted with AES-256-GCM. The console uses JWT authentication with built-in login rate limiting, and passwords are always masked in API responses and logs.

## Ports

- `5080`: Web console and REST API port (HTTP), opened in the browser after installation.
- `33060`: MySQL proxy port; applications connect here to reach backend databases (MySQL protocol).

## Persistent Data

| Container Path | Description |
| --- | --- |
| `/app/data` | SQLite configuration database, migration backups, single-instance lock |
| `/app/secrets` | Encryption master key, JWT key, initial admin password file |
| `/app/logs` | Rolling log files (7-day retention) |

## Usage Notes

After installation, open `http://<panel-address>:<HTTP-port>` and sign in with the administrator account configured during installation (default `admin / admin123`). **Change the password immediately after the first login.**

Create a project in the console, add primary/replica connections, and test connectivity. Then use the replication wizard to initialize replication and enable failover and read/write splitting. Point your applications at `server-ip:proxy-port` and use the proxy accounts created inside the project.

> The proxy listens on a fixed container port `33060`. To change the proxy port, adjust it in "System Settings" of the console and update the port mapping of this app accordingly, then recreate the container. Changing only the host-side mapping does not change the in-container listener.

Production recommendations:

1. Place the console behind a trusted gateway or firewall, or restrict access to port `5080`.
2. Explicitly set a JWT signing key (at least 32 bytes). If left empty, one is generated on first start and persisted to `secrets/jwt.key`, which is fine for single-instance deployments.
3. Back up the `data/` and `secrets/` directories regularly.
