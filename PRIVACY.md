# OpenFamily on TOS privacy policy

The NAS administrator runs this OpenFamily instance. It stores account names, email addresses and password hashes, family membership and birthdays, calendar and health events entered by users, tasks, shopping and meal plans, budgets, preferences, and notification settings. It uses these records to manage authentication, show family information and send selected reminders. Records are stored in PostgreSQL on the NAS; access depends on the member's role and the feature's sharing settings.

The app can send web-push notifications to browser push services when a user subscribes. This can send the subscription endpoint and encrypted reminder content. Optional email, SSO, CalDAV and recipe imports contact their configured services and transmit the selected fields or credentials. The container registry receives ordinary request metadata when the NAS downloads the image.

Records persist until removed, subject to the NAS backup schedule. Use app settings and its export tools to view, correct, delete, or export applicable information. Ask the NAS administrator about accounts, service logs, or backup removal. For package questions, use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-openfamily/issues). Keep personal or family information out of public issue reports.

The package uses generated instance secrets and local authentication. Keep the database, secrets and backups private, and use HTTPS for remote connections.
