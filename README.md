# Digarr for TerraMaster TOS 7

Digarr is a self-hosted music discovery app: it finds new artists and albums from your listening history (ListenBrainz, Last.fm, Spotify, Plex, Jellyfin…) or from a mood, with recommendations from the AI provider of your choice (OpenAI, Anthropic, Gemini, Ollama or any OpenAI-compatible endpoint). Review, preview and send what you like to Lidarr, slskd or a playlist.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [Digarr](https://github.com/iuliandita/digarr), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-digarr/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: http://<NAS-IP>:13000

## Features

- Discovery from listening history (ListenBrainz, Last.fm, Spotify, Plex, Jellyfin, Emby, Subsonic, Discogs) or from a mood
- Bring your own AI provider: OpenAI, Anthropic, Gemini, Ollama or any OpenAI-compatible endpoint, configured in the web UI
- Review, preview, approve or block suggestions; send approvals to Lidarr or slskd
- Scheduled discovery modes and playlists exported to Spotify, Navidrome, Jellyfin, Emby, Plex or M3U/XSPF
- Multi-user with per-user queues; embedded database (no extra container)

## How to use

1. Open http://&lt;NAS-IP&gt;:13000 and create the first account (password of at least 12 characters). It becomes the administrator; local self-registration then closes.
2. In the setup wizard choose Lidarr, Emby or discovery-only, then set the AI provider: OpenAI, Anthropic, Gemini, Ollama (for a local model, for example http://&lt;NAS-IP&gt;:11434) or any OpenAI-compatible base URL, with its model and API key. You can change it later in Settings.
3. Connect listening sources (ListenBrainz, Last.fm, Spotify, Plex, Jellyfin…) in Settings → Connections, then run a discovery mode.
4. Saved API keys are encrypted with the key in secrets/encryption-key (app data folder). Back up that file together with data/.
5. For access from outside your LAN, use an HTTPS reverse proxy.

## Package details

| Item | Value |
|---|---|
| App ID | digarr |
| Package version | 2.5.0 |
| Image | iuliandita/digarr:2.5.0 (Docker Hub) |
| Multi-arch index digest | sha256:03b34dec7ac69a2cf5311db21ea2ade649e14a50d573d87a545199783d6c973f |
| x86_64 digest | sha256:05513c99bcfa8b1ccdb4001c75c254b395ca0e48fbaea2d4a695ca1f9d3d2f20 |
| aarch64 digest | sha256:86453f0d64a34587a32bf4504a528c68f98e2799fd627a82693ffaab081d6b9c |
| User | 1000:1000 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 13000 | 3000 | web interface (http) |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/digarr/data` | `/app/data` | embedded PostgreSQL database (PGlite): accounts, settings, recommendations |
| `DockerAppData/digarr/backups` | `/app/backups` | automatic pre-migration backups |
| `DockerAppData/digarr/secrets` | `/app/secrets` | encryption-key (mode 600) that seals saved API keys and tokens |

Archives (dist/):

~~~
f98ee47ed2026ff98cad0419e9548409a2160333844c37cf9e3753c231c4e5ce  digarr_x86_64.tar.gz
8491504b76185bec93fc67b37d9a73d6c1e212a27d8305398bbb6f6681ad7064  digarr_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). Digarr itself: MIT, see [NOTICE](NOTICE).
