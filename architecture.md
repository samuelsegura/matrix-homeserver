# Architecture

## Overview

Matrix homeserver deployed on a VPS with reverse proxy, SSL termination, and PostgreSQL backend.

## Component Flow
```
┌─────────────────────────────────────────────┐
│            Internet (Clients)               │
│        FluffyChat, Element, etc.            │
└──────────────────┬──────────────────────────┘
                   │
                   │ HTTPS (443)
                   │ TLS 1.2+
                   ▼
         ┌─────────────────────┐
         │   Nginx :80/443     │
         │  Reverse Proxy      │
         │  - SSL termination  │
         │  - .well-known      │
         └──────────┬──────────┘
                    │
                    │ HTTP (8008)
                    │ localhost only
                    ▼
         ┌─────────────────────┐
         │   Synapse :8008     │
         │  Matrix Homeserver  │
         │  - User auth        │
         │  - Message routing  │
         │  - Federation       │
         └──────────┬──────────┘
                    │
                    │ PostgreSQL protocol
                    │ localhost only
                    ▼
         ┌─────────────────────┐
         │  PostgreSQL :5432   │
         │  - Users table      │
         │  - Events/messages  │
         │  - Room state       │
         └─────────────────────┘
```

## Network Exposure

| Service | Port | Binding | Public |
|---------|------|---------|--------|
| Nginx | 80 | 0.0.0.0 | Yes (redirect to 443) |
| Nginx | 443 | 0.0.0.0 | Yes (SSL) |
| Synapse | 8008 | 127.0.0.1 | No |
| PostgreSQL | 5432 | 127.0.0.1 | No |

## Request Flow Example

### Client Login
```
1. FluffyChat → https://matrix.example.com/.well-known/matrix/client
   Response: {"m.homeserver": {"base_url": "https://matrix.example.com"}}

2. FluffyChat → POST https://matrix.example.com/_matrix/client/r0/login
   Body: {"type": "m.login.password", "user": "alice", "password": "..."}
   
3. Nginx receives request, forwards to Synapse at localhost:8008

4. Synapse queries PostgreSQL for user credentials

5. Synapse returns access token

6. FluffyChat stores token for subsequent requests
```

### Sending a Message
```
1. FluffyChat → PUT https://matrix.example.com/_matrix/client/r0/rooms/!abc:example.com/send/m.room.message/txn123
   Headers: Authorization: Bearer <token>
   Body: {"msgtype": "m.text", "body": "Hello"}

2. Nginx → Synapse :8008

3. Synapse:
   - Validates token
   - Stores event in PostgreSQL
   - Notifies other room members via /sync

4. Response: {"event_id": "$xyz"}
```

## Security Layers

1. **Network**: Firewall (UFW) blocks all except 80/443/22
2. **Transport**: TLS 1.2+ with Let's Encrypt certificates
3. **Application**: Synapse validates all requests
4. **Data**: PostgreSQL access restricted to localhost
5. **Authentication**: SSH key-only, no password auth

## File Locations
```
/opt/synapse/
├── homeserver.yaml          # Main config
├── venv/                    # Python virtualenv
└── media_store/             # Uploaded files

/etc/nginx/sites-enabled/
└── matrix.example.com       # Reverse proxy config

/var/lib/postgresql/16/main/ # Database files

/etc/letsencrypt/live/matrix.example.com/
├── fullchain.pem            # SSL certificate
└── privkey.pem              # SSL private key
```

## Federation

Matrix servers federate using server-to-server API on port 8448 or via delegation.

This setup uses delegation via `.well-known/matrix/server`:
```json
{
  "m.server": "matrix.example.com:443"
}
```

External servers connect to port 443, Nginx proxies `/_matrix/federation/*` to Synapse.

## Monitoring Points

- Nginx access/error logs: `/var/log/nginx/`
- Synapse logs: Check via `journalctl -u synapse`
- PostgreSQL logs: `/var/log/postgresql/`
- SSL renewal: `certbot renew --dry-run`
