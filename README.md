# OpenFamily for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open it from the desktop or visit `http://<NAS IP>:19207` on a trusted network. Register your family owner account, invite family members and open the calendar, chores or shopping list.

The package runs the API and its private PostgreSQL database as separate non-root services. The first startup generates keys for login, PostgreSQL and browser notifications. The `database` and `secrets` directories under TOS application data hold the PostgreSQL files and keys. Stop OpenFamily before making a filesystem backup, and restrict access to the data and backups.

Use a trusted HTTPS reverse proxy for remote access. Optional notification, authentication and import integrations can be configured following the upstream guide.

[Upstream project](https://openfamily.fr/) · [Upstream AGPL-3.0 license](https://github.com/NexaFlowFrance/OpenFamily/tree/v2.2.0) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的安装包。从桌面打开应用，或在可信网络访问 `http://<NAS IP>:19207`。先注册家庭所有者账号，然后邀请成员，使用日程、家务和购物清单。

PostgreSQL 数据和首次生成的密钥存放在挂载至 `/data` 的 TOS 应用数据目录。备份前请停止应用，并限制数据和备份的访问权限。远程访问时使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
