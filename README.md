# Homelab

La configuration de mon serveur personnel : un ThinkCentre M800 sous Debian 13, allumé en permanence depuis fin 2025. J'y héberge mes services plutôt que de dépendre de clouds commerciaux.

```mermaid
flowchart LR
    I((Internet)) -->|HTTPS| P[Nginx Proxy Manager]
    V((VPN WireGuard<br/>AmneziaWG)) --> S
    subgraph S[ThinkCentre M800 · Debian 13 · Docker]
        P --> N[Nextcloud]
        P --> IM[Immich]
        P --> VW[Vaultwarden]
        P --> J[Jellyfin]
        H[Home Assistant]
        A[AdGuard Home]
        PL[Paperless-ngx]
    end
```

## Services

| Service | Rôle |
| --- | --- |
| Nginx Proxy Manager | Reverse proxy et certificats HTTPS |
| WireGuard / AmneziaWG | Accès à distance |
| AdGuard Home | DNS et blocage des publicités |
| Vaultwarden | Mots de passe |
| Nextcloud | Fichiers |
| Immich | Photos ([compose officiel](https://docs.immich.app/install/docker-compose)) |
| Paperless-ngx | Documents numérisés |
| Jellyfin | Films et séries |
| Home Assistant | Domotique |

## Principes

- Un dossier et un `docker-compose.yml` par service
- Secrets dans des fichiers `.env`, jamais dans Git
- SSH par clé uniquement, connexion root interdite, fail2ban et pare-feu

## Utilisation

```bash
cd vaultwarden
cp ../.env.example .env    # garder et remplir les lignes utiles
docker compose up -d
```

Ces fichiers sont une version nettoyée de ma configuration : domaines, adresses et chemins ont été remplacés.
