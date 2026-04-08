# Pterodactyl panel — deployment notes

This repo is **not** a full Pterodactyl install. Keep your panel code on the server; use official Pterodactyl docs for installs and upgrades.

## Security

- **Never commit** `.env` from the panel. It contains `APP_KEY`, database passwords, and mail credentials.
- If `.env` was ever copied into a backup folder, **rotate** `APP_KEY` and DB passwords after any leak.

## Reference

- `.env.example` is the upstream-style template (empty secrets). Copy to `.env` on the server only.

## Official docs

- [Pterodactyl Panel](https://pterodactyl.io/panel/1.0/getting_started.html)
