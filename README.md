# docker-media-server

Basic Docker Compose template for a personal media server stack.

## Status

[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://raw.githubusercontent.com/rolodoom/docker-media-server/main/LICENSE)

## Services

- Bazarr (subtitles)
- Radarr (movies)
- Sonarr (TV shows)
- Lidarr (music)
- qBittorrent (downloads)
- Prowlarr (indexers)
- Jellyfin (media server)

## Requirements

- Docker
- Docker Compose

## Setup

```bash
git clone https://github.com/rolodoom/docker-media-server
cd docker_media_server
cp .env.example .env
```

Edit `.env`:

```env
PUID=1000
PGID=1000
TZ=America/Bogota

MOVIES_PATH=/path/to/movies
TV_PATH=/path/to/tv
MUSIC_PATH=/path/to/music
DOWNLOADS_PATH=/path/to/downloads
BACKUPS_PATH=/path/to/backups

PUBLISHED_SERVER_URL=http://localhost
```

Start:

```bash
docker compose up -d
```

## Access

- Jellyfin → http://localhost:8096
- Radarr → http://localhost:7878
- Sonarr → http://localhost:8989
- Lidarr → http://localhost:8686
- Bazarr → http://localhost:6767
- Prowlarr → http://localhost:9696
- qBittorrent → http://localhost:8080

## Notes

- `config/` is ignored (runtime data)
- `.env` is not committed
- Ensure all paths exist before starting

## Purpose

This repo is a **base template** for quickly deploying a media server stack.

## Bugs and Issues

Have a bug or an issue with this template? [Open a new issue](https://github.com/rolodoom/docker-media-server/issues) here on GitHub.

## License

This code in this repository is released under the [MIT](https://raw.githubusercontent.com/rolodoom/docker-media-server/main/LICENSE) license, which means you can use it for any purpose, even for commercial projects. In other words, do what you want with it. The only requirement with the MIT License is that the license and copyright notice must be provided with the software.
