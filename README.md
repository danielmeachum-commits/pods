# pods

Docker Compose files for self-hosted services running on this machine.

## Structure

| Directory     | Service(s)                  |
|---------------|-----------------------------|
| `immich/`     | Immich (photo management)   |
| `media/`      | Jellyfin + arr stack        |
| `navidrome/`  | Navidrome (music server)    |
| `vaultwarden/`| Vaultwarden (password mgr)  |
| `ai/`         | AI / local model services   |

## Notes

- Compose files live in this repo.
- `.env` files are **gitignored** — keep secrets out of version control.
- Media data lives at `/mnt/media`.
- App state / config lives at `/opt/appdata`.
