# Privacy policy — Digarr for TerraMaster TOS 7

Last updated: 2026-12-28. This policy covers the TOS 7 package of Digarr published by Venel (https://github.com/v3nel/tos-digarr). The package runs the upstream application (https://github.com/iuliandita/digarr) on your own NAS.

## 1. Who is responsible (Data Controller)

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics, and no crash reports are added by the package.

## 2. What is stored, and where (Data Flow)

All data stays on your NAS, under the application data folder (`/Volume1/DockerAppData/digarr`):

- Accounts (user names, bcrypt/argon password hashes, sessions), your settings, connected-service credentials (encrypted with AES-256-GCM using the local encryption key), listening-history snapshots and recommendations.
- DockerAppData/digarr/data (mounted at /app/data): embedded PostgreSQL database (PGlite): accounts, settings, recommendations
- DockerAppData/digarr/backups (mounted at /app/backups): automatic pre-migration backups
- DockerAppData/digarr/secrets (mounted at /app/secrets): encryption-key (mode 600) that seals saved API keys and tokens

## 3. Retention period

Data is kept on your NAS until you delete it in the application or remove the application data folder. Container logs are rotated automatically (3 files of 10 MB). Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is permanently removed.

## 4. Your rights & self-service procedure (Access, Rectification, Export, Deletion)

Because all data is stored locally on your own NAS, you can exercise every data subject right directly without contacting a third party (GDPR Articles 15–21 where applicable):

- **Access**: Open the application web UI or browse `/Volume1/DockerAppData/digarr` via the TOS File Manager to inspect all stored files and records.
- **Rectification (Correction)**: Edit or update records directly inside the application UI, or edit configuration files under `/Volume1/DockerAppData/digarr`.
- **Portability (Export)**: Export data from the application UI (where supported) or copy the `/Volume1/DockerAppData/digarr` folder via the TOS File Manager or NAS backup tools.
- **Erasure (Deletion)**: Delete individual items inside the application UI, or erase all application data via App Center → Digarr → Uninstall → "Delete application data" (or delete `/Volume1/DockerAppData/digarr` in File Manager).

If other users access your NAS instance, you (the NAS administrator) are responsible for responding to their rights requests.

## 5. Security measures

- The containers run as a non-root user (UID:GID 1000:1000), with all Linux capabilities dropped and no-new-privileges set.
- No privileged mode, no host network, no Docker socket and no reserved TOS system port are used.
- The image is pulled from Docker Hub and pinned by digest (iuliandita/digarr:2.5.0).
- Service credentials are encrypted at rest with a random 256-bit key generated on first start (secrets/encryption-key, mode 600).
- Self-registration closes after the first account; sessions use HttpOnly cookies.
- Container hardening: runs as non-root UID:GID, `cap_drop: [ALL]`, `no-new-privileges:true`, `init: true`, no `--privileged`, no `network_mode: host`, and restrictive file permissions (`0700`/`0600`) on generated secrets/config.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Third-party APIs & data sharing

The TOS 7 package itself shares no data with any third party. Outbound network connections and third-party APIs used by the application:

- Only the services you configure are contacted: your AI provider receives discovery prompts (artist and album names from your library or history); a local model such as Ollama keeps these requests on your network.
- Metadata services (MusicBrainz, Last.fm, ListenBrainz, Deezer, Spotify, Bandcamp, TIDAL) receive lookups for artists and albums; media servers and Lidarr/slskd that you connect receive the requests you make.
- Embedded audio previews load from their providers in your browser.
- Nothing is sent to the package author or to any analytics service.

*(If no external services are listed above, the application operates 100% locally with zero third-party API calls or external data transfers.)*

## 7. Deletion channel and contact

- **Deletion channel**: App Center → Digarr → Uninstall → choose to delete the application data, or delete the folder `/Volume1/DockerAppData/digarr` in the TOS File Manager.
- **Package or policy questions**: Open an issue at https://github.com/v3nel/tos-digarr/issues (no account data is needed; do not post personal data).
- **Upstream application support**: https://github.com/iuliandita/digarr/issues

## Résumé en français

Toutes les données restent localement sur votre NAS, dans `/Volume1/DockerAppData/digarr`. L'auteur du paquet ne reçoit aucune donnée (aucune télémétrie). Conservation : jusqu'à suppression par vos soins. Vos droits (accès, rectification, export, suppression) s'exercent directement via l'interface de l'app ou le gestionnaire de fichiers TOS. Partage tiers : aucun par le paquet (voir section 6 pour les connexions réseau de l'application). Suppression : désinstaller l'app en cochant la suppression des données, ou supprimer le dossier. Contact : https://github.com/v3nel/tos-digarr/issues
