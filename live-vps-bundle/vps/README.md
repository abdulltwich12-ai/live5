# VPS Bundle

Questo bundle avvia i servizi necessari per:

- websocket realtime del progetto
- dirette RTMP/HLS con SRS
- reverse proxy HTTPS con Caddy
- database PostgreSQL persistente per utenti e ricerca

## Struttura

- `vps/docker-compose.yml`: stack completo VPS
- `vps/.env.example`: variabili da configurare
- `vps/deploy.sh`: avvio rapido del deploy
- `server/`: backend realtime
- `infra/`: Caddy, SRS e config live

## Requisiti VPS

- Ubuntu 22.04 o simile
- Docker e Docker Compose plugin installati
- porte aperte: `80`, `443`, `1935`
- dominio puntato alla VPS

## Deploy

1. Copia su VPS le cartelle `server`, `infra` e `vps`.
2. Vai nella cartella `vps`.
3. Crea `.env` partendo da `.env.example`.
4. Avvia:

```bash
chmod +x deploy.sh
./deploy.sh
```

## Database

Il database e` PostgreSQL e usa il volume Docker `postgres_data`.

Il server salva gli utenti nella tabella `users` usando:

- `user_id`
- `username`
- `last_seen_epoch_ms`

Se `DB_URL` non e` configurato, il server usa ancora il fallback locale su file `data/users.json`.
Nel bundle VPS il database e` gia` collegato, quindi in produzione verra` usato Postgres.

## Endpoint utili

- `GET /` health base
- `GET /stream-config?userId=...` configurazione stream
- `GET /users?query=nome&limit=50` ricerca utenti persistita su Postgres
- `WS /ws` realtime websocket

## Note live

- pubblicazione RTMP: `rtmp://PUBLIC_DOMAIN/live`
- playback HLS: `https://PUBLIC_DOMAIN/live/...m3u8`
- SRS espone RTMP sulla porta `1935`
- Caddy serve HTTPS e fa proxy a realtime e HLS
