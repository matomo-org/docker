# Matomo 6 – stack self-hosted dla Portainera

Stack Docker Compose do wdrożenia przez Portainer jako stack GitHubowy.

| Element | Wartość |
|---|---|
| Obraz aplikacji | `matomo:6.0.0-apache` (oficjalny, matomo-org/docker) |
| Baza | `mariadb:11.4` |
| Port panelu | `MATOMO_HTTP_PORT`, domyślnie `8080` |
| Prefiks tabel | `matomo_` |

## Pliki

- `docker-compose.yml` – definicja stacka
- `.env.example` – ustawienia do skopiowania do `Env` w Portainerze

## Wolumeny (dane trafiają tutaj)

| Wolumen | Zawartość |
|---|---|
| `matomo-db` | dane bazy MariaDB |
| `matomo-app` | pliki aplikacji Matomo |
| `matomo-config` | `config.php`, `config.ini.php` |
| `matomo-plugins` | zainstalowane pluginy |
| `matomo-tmp` | cache, session, logs |
| `matomo-archive` | archiwum raportów |

Wolumeny nazywają się prefiksem projektu: `matomo_matomo-db`.

## Sekrety

Stack używa dwóch external secrets, więc hasła nie leżą w pliku compose ani w `Env`:

- `matomo_db_root`
- `matomo_db_pass`

Utwórz je przed wdrożeniem w Portainerze (Secrets → + Add secret, typ `Text`, nazwa i wartość).

## Wdrożenie

1. Utwórz dwa sekrety.
2. Portainer → Stacks → Add stack → Deployment method **Git**.
3. Repository: `https://github.com/marcinkuk/docker.git`
4. Branch: `matomo-stack`
5. Build path: `/stack`
6. W sekcji **Environment variables** dodaj `MATOMO_HTTP_PORT` (jeśli 8080 jest zajęty).
7. Deploy the stack.
8. Po starcie wejdź na `http://<host>:<port>` i dokończ instalację Matomo (utworzenie konta użytkownika, dodanie pierwszej witryny, kod śledzący).

## Aktualizacja

Zmianę w compose zatwierdź w branchu `matomo-stack` i w Portainerze kliknij **Redeploy stack**. Wersję Matomo podnosisz zmieniając tag obrazu; wolumeny zostają.
