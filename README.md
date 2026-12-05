# DSharpProxySQL — 1Panel 本地应用仓库

本仓库用于维护 SharpProxySQL 的 [1Panel](https://1panel.cn/) 应用商店安装包(本地应用格式),遵循 1Panel v2 应用规范:`data.yml` 应用元数据 + 版本目录 + `docker-compose.yml` 安装模板。

仓库地址:https://github.com/CsharpChen/DSharpProxySQL

---

## 包含应用

| 应用 | 说明 | 镜像 | 架构 |
| --- | --- | --- | --- |
| `sharpproxysql` | MySQL 高可用代理与 Web 控制台,支持读写分离、复制向导、自动故障转移与自动切回、SQL 审计 | `docker.1ms.run/csharpchen/sharpproxysql:latest` | amd64 |

---

## 目录结构

```
.
├── apps/
│   └── sharpproxysql/
│       ├── data.yml                 # 应用元数据(名称、分类、多语言简介)
│       ├── logo.png                 # 应用图标(600x600)
│       ├── README.md                # 商店内展示的应用介绍(中文)
│       ├── README_en.md             # 商店内展示的应用介绍(英文)
│       └── latest/
│           ├── data.yml             # 安装表单字段(端口、账号等)
│           └── docker-compose.yml   # 容器编排模板
└── init.sh                          # 一键部署到 1Panel 本地应用目录
```

---

## 安装到 1Panel

前提:1Panel 已安装,且到 `docker.1ms.run` 镜像加速地址可正常拉取镜像。

**方式一:一键脚本(推荐,在服务器上执行)**

```bash
git clone https://github.com/CsharpChen/DSharpProxySQL.git
cd DSharpProxySQL
sudo bash init.sh
```

完成后打开 1Panel 面板 →「应用商店」→ 本地应用分类,即可找到 SharpProxySQL 并安装。重新执行脚本会先删除旧包再复制,可用于更新应用包。

---

## 应用参数

安装时可在面板表单中修改,以下为默认值。

### 端口

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `PANEL_APP_PORT_HTTP` | `5080` | Web 控制台与 REST API(HTTP) |
| `PANEL_APP_PORT_PROXY` | `33060` | MySQL 代理端口,业务应用连接此端口 |

### 挂载

| 宿主机目录 | 容器路径 | 内容 |
| --- | --- | --- |
| `./data` | `/app/data` | SQLite 配置库、迁移备份、单实例锁 |
| `./secrets` | `/app/secrets` | AES 主密钥、JWT 密钥、初始管理员密码文件 |
| `./logs` | `/app/logs` | 滚动日志(保留 7 天) |

> 宿主机目录在安装时由 1Panel/Docker 自动创建于应用安装目录(`/opt/1panel/apps/sharpproxysql/sharpproxysql/`)旁,无需预置。

### 环境变量

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `SPS_ADMIN_USERNAME` | `admin` | 控制台管理员用户名 |
| `SPS_ADMIN_PASSWORD` | `admin123` | 控制台管理员密码,首次登录后请立即修改 |
| `SPS_Jwt__SigningKey` | 空 | JWT 签名密钥(≥32 字节);留空首次启动自动生成并持久化到 `secrets/jwt.key` |
| `TZ` | `Asia/Shanghai` | 容器时区 |

---

## 镜像发布

镜像由 `dotnet publish` 容器发布目标构建并推送,与本仓库解耦:

```bash
dotnet publish /t:PublishContainer --os linux --arch x64 \
  -p ContainerRegistry=docker.io \
  -p ContainerRepository=csharpchen/sharpproxysql
```

- 商店模板使用加速地址 `docker.1ms.run/csharpchen/sharpproxysql:latest`(与 Docker Hub 同镜像);若服务器可直连 Docker Hub,可将 `latest/docker-compose.yml` 中的镜像改为 `docker.io/csharpchen/sharpproxysql:latest`。
- 仅提供 `linux/amd64` 架构镜像。
- 更新镜像后在 1Panel 中「重建」应用容器即可生效(注意保留数据卷)。

---

## 版本说明

- `latest/` 版本目录对应镜像 `:latest` 标签,为当前唯一的安装版本。
- 如需并行提供多个版本,复制 `latest/` 为版本号目录(如 `1.0.0/`)并保持两份 `data.yml` 内容同步,1Panel 会按版本目录展示可选版本。

---

## 注意事项

1. **`user: root`**:`dotnet publish /t:PublishContainer` 生成的镜像默认以非 root 的 `app` 用户运行,而 1Panel 创建的挂载目录属于 root,不加此行将因无法写入 `data/secrets/logs` 而启动失败。
2. **代理端口**:容器内代理端口固定为 `33060`。若在控制台「系统设置」中修改代理端口,需同步修改 `docker-compose.yml` 的端口映射并重建容器。
3. **首次登录**:默认账号 `admin / admin123`,登录后请在「管理员账号」中立即修改密码。
4. **备份**:升级或迁移前请备份 `data/` 与 `secrets/` 目录;`secrets/` 中的主密钥丢失将导致已加密的连接密码无法解密。
