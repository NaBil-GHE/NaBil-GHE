# Nabil Ghenissa

**Backend & Systems Developer** · Oran, Algeria

I'm a Master's student in Networks and Distributed Systems at USTO-MB. I work mainly on backend services, networked applications and Linux tooling, and I also build web and mobile front ends when a project needs them.

[Portfolio](https://www.nabilll.tech) · [LinkedIn](https://www.linkedin.com/in/nabil-ghenissa) · [Email](mailto:ghenissanabil1@gmail.com)

## Selected Engineering Projects

### [NABIL Store](https://store.nabilll.tech)

An Arabic e-commerce storefront and admin dashboard for cash-on-delivery orders in Algeria.

- Checkout is a single PostgreSQL transaction: row locks prevent overselling a size or colour, and an idempotency key prevents duplicate orders.
- The dashboard has role-based access and keeps a ledger of inventory movements.

`Next.js` `TypeScript` `PostgreSQL` `Supabase`

### [Portfolio & Backend Platform](https://www.nabilll.tech)

My portfolio and blog, with the backend and admin console that run them.

- Live support chat and uptime monitoring are built into one Express API rather than added as third-party widgets.
- Visitor analytics work without cookies, using salted hashes that change daily.

`Next.js` `Express` `Prisma` `PostgreSQL` `Socket.IO`

### [DropMesh](https://github.com/NaBil-GHE/DropMesh)

Browser-to-browser file and text transfer without uploading the data to a server.

- The server only handles WebRTC signaling; files travel over a DataChannel, in chunks with backpressure and a SHA-256 integrity check.
- An optional passphrase adds AES-256-GCM encryption on top of the WebRTC transport encryption.

`TypeScript` `WebRTC` `WebSocket` `Next.js`

### [HP Battery Control](https://github.com/NaBil-GHE/hp-battery-control)

Battery monitoring on Linux, plus access to the HP Battery Health Manager firmware setting on supported laptops.

- The UI never runs as root. Only profile changes go through `pkexec`.
- Firmware writes are limited to an allowlist of verified kernels, and the original value is saved for restore.

`Python` `QML` `sysfs` `polkit` `systemd`

### [Nabil Ember](https://github.com/NaBil-GHE/nabil-ember-dotfiles)

A KDE Plasma 6 desktop setup with custom widgets that can be installed and rolled back.

- The widgets share one QML design system and use KDE's event-driven models instead of polling shell commands.
- The installer backs up the existing configuration before changing it.

`QML` `KDE Plasma 6` `Bash` `Python`

### Football Platform

A league management REST API with a separate admin panel: [football-api](https://github.com/NaBil-GHE/football-api) · [football-control-panel](https://github.com/NaBil-GHE/football-control-panel)

- Match simulation is seeded and deterministic, and reuses the same services as live matches.
- The panel keeps the access token in an HttpOnly cookie and proxies API calls on the server.

`TypeScript` `Express` `MongoDB` `Next.js`

### [Mokhalafati](https://www.nabilll.tech/projects/2eca68fb-fa28-42db-a28f-d5ccf785204b)

My final-year Bachelor's project: a mobile app and API for issuing and managing traffic fines.

- Separate flows for officers and drivers, with a QR code on each ticket for checking its status.
- Payment is simulated; there is no connection to a real payment gateway.

`Flutter` `Node.js` `Express` `Prisma` `PostgreSQL`

## Open Source & Developer Tools

- [M3U-Toolkit](https://github.com/NaBil-GHE/M3U-Toolkit): Python CLI to inspect, filter, convert and check M3U playlists.
- [telegram-support-bot](https://github.com/NaBil-GHE/telegram-support-bot): Node.js support bot with tickets and multiple admins (documented in Arabic).
- [dz-wilaya](https://github.com/NaBil-GHE/dz-wilaya): npm package for looking up Algerian provinces, in Latin or Arabic script.
- [ADB-Helper-Tool](https://github.com/NaBil-GHE/ADB-Helper-Tool): wireless ADB pairing and `scrcpy` screen mirroring without typing the commands.
- [FTP-Gateway-Auto-Detect](https://github.com/NaBil-GHE/FTP-Gateway-Auto-Detect): finds an FTP or SFTP server on the local network and opens it.
- [Custom-ETL-Engine](https://github.com/NaBil-GHE/Custom-ETL-Engine): university project with an ETL pipeline, star schema and Flask dashboard.

## Technologies

- **Backend:** Node.js, TypeScript, Express, Python, REST APIs, Socket.IO, Prisma
- **Databases:** PostgreSQL, MongoDB, SQLite, Supabase
- **Systems & networking:** Linux, Bash, TCP/IP, sockets, MQTT, WebRTC
- **Frontend & mobile:** Next.js, React, Flutter, Dart
- **Infrastructure & tools:** Docker, Git, GitHub Actions
- **Also used:** C, C++, Java

## Current Technical Interests

- Distributed systems: coordination and fault tolerance between services
- Computer networking: protocols, sockets and peer-to-peer connections
- Linux and systems programming
- Automation and developer tools

## Education

**Master's in Networks and Distributed Systems (RSD)**, USTO-MB · 2026 – present

**Bachelor's in Computer Science**, USTO-MB · 2023 – 2026

## Contact

[nabilll.tech](https://www.nabilll.tech) · [ghenissanabil1@gmail.com](mailto:ghenissanabil1@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nabil-ghenissa)
