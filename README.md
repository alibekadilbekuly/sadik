# Бөбекжай

A responsive, bilingual (Kazakh/Russian) management portal for one kindergarten. The app includes administrator, educator, and parent accounts; child records; groups; parent links; daily attendance; announcements; a private photo gallery; and meal menus. It has no finance module.

Administrators use **Users / Қолданушылар** to create any account type, choose its email login and initial password, link parents to children, change roles and account details, reset passwords, or disable accounts. Disabling an account and changing its password immediately revoke its active sessions. The last active administrator is protected from accidental removal. Administrators can also edit child profiles and group assignments and edit or remove announcements.

## Run locally

Requires Node.js 22 or newer. No third-party packages are needed.

```sh
e
```

Open [http://localhost:3000](http://localhost:3000). The local development run creates a **fictional demo environment** with these accounts:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@bobekzhai.local` | `Admin-demo-2026!` |
| Educator | `educator@bobekzhai.local` | `Staff-demo-2026!` |
| Parent | `parent@bobekzhai.local` | `Parent-demo-2026!` |

The demo child and all other demo records are fictional. Do not add real child data to a public demo.

## Production deployment in Kazakhstan

The app stores child records and photos in its database and local files. Before entering real personal data, choose infrastructure whose database, photo storage, and backups remain in Kazakhstan, confirm storage location and access terms with the provider, enable HTTPS, and make encrypted backups. Kazakhstan's personal-data law states that the database holding personal data must be located in Kazakhstan; review the current law and the kindergarten's obligations with a qualified local specialist: [Adilet, Law on Personal Data and Their Protection](https://adilet.zan.kz/rus/docs/Z1300000094).

The included production Compose setup is for a **single Kazakhstan-based VPS** with a domain name pointed to that server. It runs the app and Caddy TLS proxy, and keeps the SQLite database and private photos in a Docker volume. Use a provider plan with persistent storage and a documented backup facility. Avoid overseas serverless hosting for real child data.

1. Create a Linux VPS in a Kazakhstan data center and attach a domain name. Point the domain's DNS A record to the VPS IP. Configure its firewall to permit inbound TCP ports 80 and 443, and SSH only from trusted admin addresses.
2. Install Docker Engine and the Docker Compose plugin on the server. Upload or clone this private project repository onto the server. Keep the repository private.
3. In the project directory on the server, create a `.env` file (do not commit it):

   ```env
   PUBLIC_DOMAIN=your-domain.example
   SESSION_SECRET=paste-a-unique-random-secret-here
   ```

   Generate the secret on the server with `node -e "console.log(require('node:crypto').randomBytes(48).toString('base64url'))"`. Never send or commit the secret.

4. Start the service with `docker compose -f docker-compose.production.yml up --build -d`. Caddy requests and renews the HTTPS certificate automatically after the domain DNS has propagated and ports 80/443 are reachable.
5. Open `https://your-domain.example` and create the first administrator with a unique password. Demo accounts and demo records are disabled in production by default.
6. Before inviting families, configure provider disk encryption and encrypted off-server backups that are also stored in Kazakhstan. Test restoring a backup, keep a second administrator account, and document who may view or export child data.

This setup is single-instance SQLite. It does not provide an independent backup service by itself; the VPS provider's disk snapshots are not a substitute for encrypted backups kept separately. If usage grows or you need managed database failover, the app needs a PostgreSQL migration and hosting that keeps the database, file storage, and backups in Kazakhstan.

## Security and access

- Passwords are salted and derived with Node's scrypt; sessions are random, stored as hashes, HttpOnly and SameSite cookies, expire after eight hours, and use Secure cookies in production.
- Mutations require a session CSRF token and same-origin requests. Login attempts are rate limited. Responses are not cached and have restrictive browser security headers.
- Authorization is enforced by the server for every resource. Administrators manage all records, educators see children in assigned groups, and parents see only linked children. Parent responses omit the national identity number, address, and medical notes. Photo bytes require an authenticated session and applicable group access.
- Keep the app behind HTTPS, protect the host and backups, use unique accounts, promptly disable departed users, and collect only information the kindergarten actually needs. Configure the hosting region and retention practices to meet local privacy obligations before storing real data.
- The initial setup page is available only until an administrator has been created. Use a strong unique admin password and add individual staff and parent accounts from the app.

## Checks

```sh
npm test
```

The automated integration test starts an isolated production-mode server and checks first-run setup, login, role restrictions, child data visibility, and attendance permissions.

## Current scope

Core data-entry and viewing flows are implemented. Photo gallery upload supports JPEG, PNG, and WebP up to 5 MB. Photo consent capture, email delivery, audit review, bulk import/export, and production database migration tooling are not yet included. Use the app as a deployable starter and complete the kindergarten's operational/privacy review before entering real children's data.
