# Privacy policy — Digarr for TerraMaster TOS 7

Last updated: 2026-12-17. This policy covers the TOS 7 package of Digarr published by Venel (https://github.com/v3nel/tos-digarr). The package runs the upstream application (https://github.com/iuliandita/digarr) on your own NAS.

## 1. Who is responsible

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics and no crash reports are added by the package.

## 2. What is stored, and where

All data stays on your NAS, under the application data folder:

- Accounts (user names, bcrypt/argon password hashes, sessions), your settings, connected-service credentials (encrypted with AES-256-GCM using the local encryption key), listening-history snapshots and recommendations.
- DockerAppData/digarr/data (mounted at /app/data): embedded PostgreSQL database (PGlite): accounts, settings, recommendations
- DockerAppData/digarr/backups (mounted at /app/backups): automatic pre-migration backups
- DockerAppData/digarr/secrets (mounted at /app/secrets): encryption-key (mode 600) that seals saved API keys and tokens

## 3. Retention period

Data is kept on your NAS until you delete it in the application or remove the application data folder. Container logs are rotated automatically (3 files of 10 MB). Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is removed.

## 4. Your rights (access, correction, export, deletion)

Because the data is on your own device, you can exercise every right directly: read, copy or export the files in the application data folder with the TOS file manager, correct or delete records in the application itself, and erase everything by uninstalling the app with "delete data" (or by deleting the folder). If other people use your instance, you are responsible for answering their requests (GDPR articles 15 to 21 where they apply).

## 5. Security measures

- The containers run as a non-root user (UID:GID 1000:1000), with all Linux capabilities dropped and no-new-privileges set.
- No privileged mode, no host network, no Docker socket and no reserved TOS system port are used.
- The image is pulled from Docker Hub and pinned by digest (iuliandita/digarr:2.5.0).
- Service credentials are encrypted at rest with a random 256-bit key generated on first start (secrets/encryption-key, mode 600).
- Self-registration closes after the first account; sessions use HttpOnly cookies.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Sharing with third parties

The package itself shares nothing. Network connections made by the application:

- Only the services you configure are contacted: your AI provider receives discovery prompts (artist and album names from your library or history); a local model such as Ollama keeps these requests on your network.
- Metadata services (MusicBrainz, Last.fm, ListenBrainz, Deezer, Spotify, Bandcamp, TIDAL) receive lookups for artists and albums; media servers and Lidarr/slskd that you connect receive the requests you make.
- Embedded audio previews load from their providers in your browser.
- Nothing is sent to the package author or to any analytics service.

## 7. Deletion channel and contact

- To delete all data: App Center → Digarr → Uninstall → choose to delete the application data, or delete the folder DockerAppData/digarr in the file manager.
- Questions about this package or this policy: open an issue at https://github.com/v3nel/tos-digarr/issues (no account data is needed; do not post personal data).
- Questions about the application itself: https://github.com/iuliandita/digarr/issues

## Résumé en français

Toutes les données restent sur votre NAS, dans le dossier DockerAppData/digarr. L'auteur du paquet ne reçoit aucune donnée (pas de télémétrie). Conservation : jusqu'à ce que vous les supprimiez. Vos droits (accès, rectification, export, suppression) s'exercent directement sur le NAS. Suppression : désinstaller l'app en choisissant de supprimer les données, ou supprimer le dossier. Contact : https://github.com/v3nel/tos-digarr/issues
