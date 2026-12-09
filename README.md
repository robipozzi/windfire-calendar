# Windfire Calendar
[![CI](https://github.com/robipozzi/windfire-calendar/actions/workflows/ci.yml/badge.svg)](https://github.com/robipozzi/windfire-calendar/actions/workflows/ci.yml)

Windfire Calendar is a Python application that wraps the Google Calendar API to query events on the **primary** calendar of a Google account. The main use case is counting how many times an event with a given title (e.g. *"Palestra"*) occurred in a period.

The same business logic is exposed in two ways:
* a **terminal application** ([app/calendarMgr.py](app/calendarMgr.py)) with an interactive, colored menu
* a secured **REST API** ([app/calendarApiServer.py](app/calendarApiServer.py)) built with FastAPI, protected by Bearer tokens verified against a Keycloak-backed Windfire Security service

The repository also includes a test client for the REST API, scripts to generate TLS certificates, and Ansible playbooks to deploy the service to a Raspberry Pi.

## Table of contents
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Python Virtual Environment](#python-virtual-environment)
- [Configuration](#configuration)
- [Configure Google Calendar API credentials](#configure-google-calendar-api-credentials)
- [Run the terminal-based application](#run-the-terminal-based-application)
- [Run the REST API service](#run-the-rest-api-service)
- [Test the REST API](#test-the-rest-api)
- [TLS certificates](#tls-certificates)
- [Deploy to Raspberry Pi](#deploy-to-raspberry-pi)
- [Dependency monitoring and CI](#dependency-monitoring-and-ci)

## Repository structure
```
windfire-calendar/
├── .github/                      # dependabot.yml and the CI workflow (workflows/ci.yml)
├── common.sh                     # shared shell variables and functions (colors, environment/platform selection, credential prompts)
├── app/                          # application code (run all app scripts from this folder)
│   ├── calendarMgr.py            # terminal application entry point
│   ├── calendarApiServer.py      # FastAPI server entry point
│   ├── apiRouter.py              # /v1 router, aggregates the routers below
│   ├── routers/                  # healthRouters.py (/v1/monitor), calendarRouters.py (/v1/calendar)
│   ├── services/calendarService.py  # Google OAuth + Google Calendar API calls
│   ├── handler/actionHandler.py  # terminal input handling and output
│   ├── models/calendarModels.py  # Pydantic request/response models
│   ├── commons.py                # Bearer token verification dependency
│   ├── middlewares.py            # HTTPS enforcement and security headers
│   ├── config/settings.py        # reads configuration from .env
│   ├── logger/loggerFactory.py   # file logger with daily rotation
│   ├── utils/dateMgr.py          # date helpers
│   ├── ssl/                      # server certificate generation script and OpenSSL configs
│   ├── .env_PLACEHOLDER          # template for app/.env
│   ├── requirements.txt          # pinned Python dependencies
│   └── *.sh                      # venv, run, start/stop scripts
├── test/                         # REST API test suite (test.py + scripts, requirements.txt)
├── deployment/                   # deploy.sh / undeploy.sh for Raspberry Pi
│   └── raspberry/                # Ansible playbooks, conf/config.yaml, tasks/ (shared deploy tasks), templates/ (.env and systemd unit)
└── img/                          # images used by this README
```

## Prerequisites
* **Python 3.11 or later** with the `venv` module (the API server uses `datetime.UTC`)
* A **Google account** and a Google Cloud project with the Google Calendar API enabled (see [Configure Google Calendar API credentials](#configure-google-calendar-api-credentials))
* The **windfire-security-client** Python package (distribution `windfire-security-client` 1.1.0 or later, import package `client`, module `client.authClient`), used by the REST API and by the test client to authenticate and verify tokens. The install scripts expect it:
  * in **development/test**: as source code in `$HOME/dev/windfire-security-client` (installed in editable mode, `pip install -e`)
  * in **production** (environment option `3`): as a single `windfire_security_client-*.whl` wheel in `$HOME/dist`. The install stops with an error if there is none or more than one, and runs `pip3 uninstall -y client` first, so the old `client` distribution (1.0.0 and earlier) does not stay in the venv next to the new one
* For the REST API: a reachable Windfire Security service
* For HTTPS: **OpenSSL** and the **Windfire Root CA** key and certificate (see [TLS certificates](#tls-certificates))
* For deployment: **Ansible**, **rsync** and SSH access to the Raspberry Pi (see [What you need before deploying](#what-you-need-before-deploying))

## Python Virtual Environment
The project uses Python Virtual Environments, so that all Python dependencies are isolated from the system-wide installation. Have a look at https://www.hostinger.com/tutorials/how-to-create-a-python-virtual-environment for more information.

The virtual environment names are defined in [common.sh](common.sh):
* `windfire-calendar` (created under `app/`) for the application
* `windfire-calendar-test` (created under `test/`) for the test client

All scripts `source ../common.sh`, so they must be run **from their own folder** (e.g. `cd app` before running app scripts).

The following scripts are available in [app/](app/) (with equivalent versions in [test/](test/)):
* **[createPythonVenv.sh](app/createPythonVenv.sh)**: creates the virtual environment if it does not exist, activates it and installs the prerequisites
* **[activatePythonVenv.sh](app/activatePythonVenv.sh)**: activates an existing virtual environment
* **[installPrereqs.sh](app/installPrereqs.sh)**: installs the Python modules pinned in `requirements.txt` (Google API client and OAuth libraries, FastAPI, Uvicorn, Pydantic, PyJWT, colorama, python-dateutil, cryptography) and the custom windfire-security-client module. Pass `3` as argument to install the production wheel (`$HOME/dist/windfire_security_client-*.whl`) instead of the editable source
* **[deactivatePythonVenv.sh](app/deactivatePythonVenv.sh)**: prints the command to deactivate the environment

The run scripts described below call `createPythonVenv.sh` automatically, so usually you don't need to run these scripts yourself. Note that the app version reinstalls prerequisites on every run, while the test version installs them only when it creates the virtual environment. To leave a virtual environment, type **deactivate** in the terminal.

## Configuration
Configuration is read from **app/.env** (loaded with python-dotenv). Copy [app/.env_PLACEHOLDER](app/.env_PLACEHOLDER) to `app/.env` and set the values; `.env` is gitignored, so never commit real secrets.

| Variable | Description |
|---|---|
| `APP_NAME` | Service name, shown in the API docs and in the health response |
| `API_HOST` | Address the API server binds to (e.g. `0.0.0.0`) |
| `API_PORT` | HTTP port (default in template: `8000`) |
| `API_PORT_SECURE` | HTTPS port, used when HTTPS is enabled (default in template: `8443`) |
| `SSL_KEYFILE` / `SSL_CERTFILE` | Server private key and certificate paths, e.g. `./ssl/windfire-calendar.key` / `./ssl/windfire-calendar.crt` |
| `ENFORCE_HTTPS` | `true` to serve over HTTPS and redirect HTTP requests to HTTPS; `false` for plain HTTP (development only) |
| `ALLOWED_HOSTS` | Comma-separated list of trusted hostnames accepted in the `Host` header (check is skipped when set to `*`) |
| `CORS_ORIGINS` | Optional comma-separated list of browser origins allowed to call the API, with scheme and port (e.g. `https://app.example.com:3000`). Empty or unset disables cross-origin requests |
| `ENABLE_API_DOCS` | `true` serves Swagger UI (`/docs`), ReDoc (`/redoc`) and `/openapi.json`, and redirects `/` to `/docs`; `false` or unset (default) serves none of them, and `/` returns `404`. `true` in the template for local use, `false` on the Pi |
| `WINDFIRE_SECURITY_DEV_HOST` / `WINDFIRE_SECURITY_DEV_PORT` | Development Windfire Security auth server (e.g. `localhost` / `8444`) |
| `WINDFIRE_SECURITY_TEST_HOST` / `WINDFIRE_SECURITY_TEST_PORT` | Test Windfire Security auth server (e.g. `localhost` / `8444`) |
| `WINDFIRE_SECURITY_PROD_HOST` / `WINDFIRE_SECURITY_PROD_PORT` | Production Windfire Security auth server (e.g. `raspberry01` / `8444`) |
| `WINDFIRE_SECURITY_SERVICE` | Service (client) name used when verifying Bearer tokens |
| `DEFAULT_LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR` or `CRITICAL`; overridden by the `LOG_LEVEL` environment variable |
| `DEFAULT_LOG_FILE` | Log file path, e.g. `logs/windfire_calendar.log`. **Required**: there is no default |
| `DEFAULT_LOG_ROTATION_WHEN` | When the log file is rotated (default `midnight`) |
| `DEFAULT_LOG_ROTATION_INTERVAL` | Rotation interval, in units of `DEFAULT_LOG_ROTATION_WHEN` (default `1`) |
| `DEFAULT_LOG_BACKUP_COUNT` | Number of rotated log files kept (default `7`) |
| `GOOGLE_CREDENTIALS_FILE` | Google OAuth client file (default `credentials.json`) |
| `GOOGLE_TOKEN_FILE` | Google OAuth token file (default `token.json`) |
| `GOOGLE_INTERACTIVE_AUTH` | Run the browser consent flow when the token is missing or cannot be refreshed (default `true`). When `false`, the token file is never written: refreshed tokens are kept in memory only |

On the Pi, `GOOGLE_CREDENTIALS_FILE` and `GOOGLE_TOKEN_FILE` are not in `.env`: the systemd unit sets them to the files it decrypts from `/etc/credstore.encrypted` (see [Deploy to Raspberry Pi](#deploy-to-raspberry-pi)).

The start scripts read only the host and port of the selected Windfire Security environment and stop if either is empty. Relative paths for the Google OAuth files are resolved against the `app/` directory, while the log file path is relative to the working directory (`app/` when you use the scripts). Logs are written **only to the log file**, not to the console.

The start scripts also pass these environment variables to the API server: `ENVIRONMENT` (`dev`, `test` or `prod`), `WINDFIRE_SECURITY_ENVIRONMENT`, `WINDFIRE_SECURITY_HOST` / `WINDFIRE_SECURITY_PORT` (resolved from the `WINDFIRE_SECURITY_<ENV>_HOST/PORT` keys above), `LOG_LEVEL`, `VERIFY_SSL_CERTS` and `ROOT_CA_PATH` (Windfire Root CA certificate, default `$HOME/opt/windfire/ssl/truststore/WindfireRootCA.crt`).

## Configure Google Calendar API credentials
The application authenticates to Google Calendar with OAuth and read-only scope (`calendar.readonly`). It needs an OAuth client file (**credentials.json**) that is not part of the repository:
1. In Google Cloud Console, go to **APIs & Services > Library** and enable **Google Calendar API**
2. Configure the **OAuth consent screen** and add your Google account as a **Test user**
3. Go to **Credentials > Create credentials > OAuth client ID**, select application type **Desktop app** and download the JSON file
4. Save it as **app/credentials.json** (or set `GOOGLE_CREDENTIALS_FILE` in `.env` to its location)

At the first run a browser window opens to grant consent. The resulting token is saved to **app/token.json** (configurable with `GOOGLE_TOKEN_FILE`) and reused afterwards; expired tokens are refreshed automatically, and if the refresh fails the consent flow runs again. If you change the scopes, delete `token.json` to re-authenticate.

If `credentials.json` is missing, the terminal application prints these setup steps and exits instead of failing with a traceback.

## Run the terminal-based application
```bash
cd app
./run-calendar.sh [1|2|3]
```
The script asks for the environment (1 = Development, 2 = Test, 3 = Production) unless it is passed as argument, creates and activates the virtual environment, installs prerequisites and runs [calendarMgr.py](app/calendarMgr.py). The environment also decides how windfire-security-client is installed: `3` uses the production wheel, `1` and `2` the editable source (see [Prerequisites](#prerequisites)).

The program presents the following menu:

![](img/launch-menu.png)

1. **Count calendar events for a specific year**: asks for a year and an event name. For the current year it counts up to today; for past years up to December 31st. Future years are rejected
2. **Count calendar events from start date up to today**: asks for a start date (day, month, year) and an event name
3. **Count calendar events from start to end date**: asks for start date, end date and event name
4. **List upcoming 10 events**: prints start time and title of the next 10 events, or *"No upcoming events found."* if there are none
5. **Exit**

Dates in the future are rejected and the user is asked again. Event names are used as a free-text search (`q` parameter of the Google Calendar API) on the primary calendar, with recurring events expanded into single occurrences, up to 1000 events per query. After each operation the menu is shown again until you choose **Exit**.

## Run the REST API service
### Start and stop
```bash
cd app
./start-apicalendar.sh [1|2|3] [--SECURITY_ENV ENV] [--LOG_LEVEL LEVEL]
```
* `1|2|3` selects the environment (Development, Test, Production); if omitted you are asked for it
* `--SECURITY_ENV` selects the Windfire Security environment used for authentication: `dev`, `test` or `prod` (or `1|2|3`); if omitted you are asked for it, and pressing Enter selects **Production**. Host and port are read from `WINDFIRE_SECURITY_<ENV>_HOST` / `WINDFIRE_SECURITY_<ENV>_PORT` in `app/.env`
* `--LOG_LEVEL` overrides `DEFAULT_LOG_LEVEL` (e.g. `DEBUG`, `ERROR`)
* `-h`/`--help` shows the help, `-v`/`--version` shows the version

The script ([start-apicalendar.sh](app/start-apicalendar.sh)) prepares the virtual environment and starts [calendarApiServer.py](app/calendarApiServer.py) with Uvicorn.

Other scripts:
* **[start-apicalendar-background.sh](app/start-apicalendar-background.sh)**: accepts the same arguments as `start-apicalendar.sh`, asks up front for the environment and the Windfire Security environment (when not given), then starts the server in background, redirecting output to `app/logs/windfire-calendar.log`
* **[stop-apicalendar.sh](app/stop-apicalendar.sh)**: finds the `calendarApiServer.py` process and sends it `SIGTERM`; if it is still running after 10 seconds, it is force-killed with `SIGKILL`

### HTTP vs HTTPS
* If `ENFORCE_HTTPS=true` and both `SSL_KEYFILE` and `SSL_CERTFILE` are set, the server starts with **HTTPS on `API_PORT_SECURE`**. It exits if the key or certificate file does not exist
* Otherwise it starts with **plain HTTP on `API_PORT`** and logs a warning. When running over plain HTTP, also set `ENFORCE_HTTPS=false`: with `ENFORCE_HTTPS=true` and no certificates, every request except the health check is redirected to `https://` on the HTTP port and fails

With `ENFORCE_HTTPS=true`, HTTP requests are redirected to HTTPS with a `307`, except for the health endpoint `/v1/monitor/health`, which stays reachable over HTTP for load balancer checks. All other responses get security headers (`Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`), and responses are GZip compressed.

HTTPS is decided from the scheme of the connection only. There is no trusted proxy in front of the API, so `X-Forwarded-Proto`, `X-Forwarded-SSL` and `X-Forwarded-For` are ignored: the middleware does not read them and Uvicorn runs with `proxy_headers=False`, so a client cannot fake HTTPS or its address with them.

### Endpoints
With `ENABLE_API_DOCS=true`, interactive API documentation is available at `/docs` (Swagger UI) and `/redoc`, the OpenAPI document at `/openapi.json`, and the root path `/` redirects to `/docs`. With `ENABLE_API_DOCS=false` (the default, and the setting on the Pi) all four return `404`.

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/v1/monitor/health` | No | Health check, returns `{"status": "healthy", "service": "<APP_NAME>"}` |
| POST | `/v1/calendar/events/count/year` | Bearer | Count events for a year (`event_title`, `year` required). For the current year it counts up to today; future years return `400` (`Invalid year, expected a year between 1 and the current year`) |
| POST | `/v1/calendar/events/count/today` | Bearer | Count events from a start date up to today (`event_title`, `start_date` required; a start date after today returns `400` (`Invalid start_date, expected a date on or before today`)) |
| POST | `/v1/calendar/events/count/range` | Bearer | Count events between two dates (`event_title`, `start_date`, `end_date` required; `start_date` must not be after `end_date`) |
| GET | `/v1/calendar/events/upcoming` | Bearer | Next 10 upcoming events |

Calendar endpoints require an `Authorization: Bearer <token>` header. The token is verified remotely through the windfire-security-client module against the `WINDFIRE_SECURITY_SERVICE` service. Requests without the header get `403`, and invalid or expired tokens get `401`. If the token cannot be checked, for example because the auth server is unreachable, `WINDFIRE_SECURITY_<ENV>_PORT` points at Keycloak (`8443`) instead of windfire-security (`8444`), or its certificate is not trusted, the API returns `503`. The cause is in `app/logs/windfire_calendar.log` and `~/logs/windfire-security-client.log`.

Example request:
```bash
curl -X POST https://localhost:8443/v1/calendar/events/count/range \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_title": "Palestra", "start_date": "2025-01-01", "end_date": "2025-12-31"}'
```
Response:
```json
{"event_title": "Palestra", "count": 42, "start_date": "2025-01-01", "end_date": "2025-12-31"}
```
The upcoming events endpoint returns `{"events": [{"id", "summary", "start", "end", "description"}, ...], "count": N}`.

Errors are returned as JSON: `422` for malformed request bodies (e.g. missing `event_title` or dates not in `YYYY-MM-DD` format), `400` for parameters missing for the specific endpoint or an invalid year, start date or date range, `401`/`403` for authentication failures, `500` for errors while calling Google Calendar (`Failed to count events`, `Failed to get upcoming events`). HTTP errors include `detail`, `path` and `timestamp`; unexpected errors return `500` with `detail` and `path` only. The `detail` is always a fixed message: exception text never reaches the response, it is logged in `app/logs/windfire_calendar.log` (with the stack trace for `500` errors).

The API does not rate-limit requests itself: rate limiting of token verification (`/verify`) lives in windfire-security.

> **Note:** the REST API also uses Google OAuth. Run the terminal application (or the server) once on a machine with a browser to create `token.json`, then deploy: `deploy.sh` encrypts it along with `credentials.json` on the Pi.

## Test the REST API
The [test/](test/) folder contains a test suite that checks every endpoint of the server over HTTPS.
```bash
cd test
./run-test.sh [-p PORT] [-e 1|2]
```
With no options, the script creates the `windfire-calendar-test` virtual environment, then asks for:
* the environment, unless passed with `-e`/`--env`. It sets the Windfire Calendar server under test, the Windfire Security server that issues the access token, and the Keycloak realm
* username (default `windfire`), password and authentication service (default `windfire-calendar-srv`)

| `-e` | Windfire Calendar | Windfire Security | Keycloak realm |
|---|---|---|---|
| 1 Development | `https://localhost:<PORT>` | `WINDFIRE_SECURITY_DEV_HOST:WINDFIRE_SECURITY_DEV_PORT` from [app/.env](app/.env) (`https://localhost:8444`) | `windfire-dev` |
| 2 Production | `https://raspberry02:<PORT>` | `https://raspberry01:8444` | `windfire` |

The client does not choose the realm: each Windfire Security server maps the service to a realm in its `server/config/service_config.json`. For Development, the local windfire-security server must map `windfire-calendar-srv` to `windfire-dev`, with that realm's client secret (see *Development realm for local login* in the windfire-security README). The authentication test reads the token issuer and fails if the realm does not match the environment.

For local environments, the script starts the servers it needs in background before the tests and stops them when the tests finish (also when they fail or you press Ctrl-C):
* **Windfire Security** (`-e 1`, when `WINDFIRE_SECURITY_DEV_HOST` in [app/.env](app/.env) is `localhost`): started with `start-auth-server-background.sh -p <WINDFIRE_SECURITY_DEV_PORT>` from the windfire-security repository, expected in `../windfire-security` next to this one (see `WINDFIRE_SECURITY_HOME` in [common.sh](common.sh)). Its output goes to `windfire-security/server/logs/windfire-security.log`. The server still needs Keycloak reachable at the `KEYCLOAK_SERVER_URL` set in its `.env`
* **Windfire Calendar** (`-e 1`): started with [start-apicalendar-background.sh](app/start-apicalendar-background.sh) in the Development environment, with Development as Windfire Security environment, so the server authenticates against the same Windfire Security server as the tests. Its output goes to `app/logs/windfire-calendar.log`

The script waits up to 120 seconds for each server's `/v1/monitor/health` endpoint to answer; if it doesn't, it prints the end of the server log and exits with `1`. A server that already answers on its port is reused and left running: only the servers the script started are stopped. If `-p` differs from `API_PORT_SECURE` in `app/.env`, the Windfire Calendar server is not started and must already be running on that port. Production servers (`raspberry01`, `raspberry02`) are never started or stopped.

[test.py](test/test.py) can also be run directly inside the virtual environment. It picks the environment from its command-line argument (`--env`), then from the `ENVIRONMENT` variable (`1|2` or `dev|prod`), and prompts only if neither is set. `--only <text>` runs just the tests whose group or name contains that text (e.g. `--only count/range`).

Other environment variables:
* `PORT`: Windfire Calendar port (default `8443`, matching `API_PORT_SECURE` in the `.env` template; `-p` sets it)
* `HTTPS_CALENDAR_SERVER_URL`: replaces the whole Windfire Calendar URL
* `EVENT_TITLE`: event title used by the count tests (default *"Palestra"*)
* `VERIFY_SSL_CERTS` / `ROOT_CA_PATH`: the server certificates are verified with the Windfire Root CA from `$HOME/opt/windfire/ssl/truststore/WindfireRootCA.crt` (`VERIFY_SSL_CERTS=true` in [common.sh](common.sh))

The suite covers:
* **Monitor**: health and the API docs. The suite detects whether the docs are enabled from `/openapi.json`: if enabled (`ENABLE_API_DOCS=true`, local `.env`), it checks the `/` → `/docs` redirect and that the OpenAPI document lists all 5 endpoints; if disabled (production), it checks that `/`, `/docs`, `/redoc` and `/openapi.json` return `404`
* **Security**: login with valid credentials and a token issued by the environment's realm (`windfire-dev` or `windfire`; this token is used by the rest of the suite), and a wrong password returning no token
* **Authorization**: every protected endpoint rejects a request with no Bearer header (401/403) or with a fake token (401)
* **Security headers**: HSTS, `X-Content-Type-Options` and `X-Frame-Options` on protected responses
* **count/year, count/today, count/range**: response schema and date ranges, plus the 400/422 errors for missing or invalid parameters
* **Consistency**: the range 1 Jan → 31 Dec 2025 returns the same count as year 2025
* **upcoming**: at most 10 events, `count` matches the list, each event has `id`, `summary`, `start` and `end`
* **Method**: `GET` on a `POST` endpoint returns 405

At the end it prints a PASS/FAIL/SKIP summary. Tests that need a token are skipped when authentication fails. `run-test.sh` exits with `0` when every test passes and `1` otherwise, so it can be used in scripts and CI.

## TLS certificates
[app/ssl/generateServerCert.sh](app/ssl/generateServerCert.sh) creates a server private key and a certificate signed by the Windfire Root CA:
```bash
cd app/ssl
./generateServerCert.sh
```
The script asks for:
* the environment:
  * **Development** / **Test**: uses [openssl_config_localhost.ext](app/ssl/openssl_config_localhost.ext) (SAN `localhost`, `127.0.0.1`) and writes files to `app/ssl`
  * **Production**: uses [openssl_config_raspberry.ext](app/ssl/openssl_config_raspberry.ext) (SAN `raspberry02`) and writes files to `$HOME/opt/windfire/ssl/certs/raspberry`
* the truststore and keystore folders that contain `WindfireRootCA.crt` and `WindfireRootCA.key` (defaults `$HOME/opt/windfire/ssl/truststore` and `$HOME/opt/windfire/ssl/keystore`)
* the server Common Name

It produces `windfire-calendar.key` and `windfire-calendar.crt`, valid for 365 days. Key and certificate files are gitignored.

The script checks the certificate with `openssl verify -x509_strict`, because Python 3.13+ TLS clients reject a certificate without an Authority Key Identifier (`Missing Authority Key Identifier`). Certificates generated before the key identifiers were added to the `.ext` files must be regenerated. `deploy.sh` only generates the production certificate when it is missing, so regenerate it before deploying.

The Windfire Root CA must already exist: create it with `createRootCA.sh` in the windfire-security repository, which asks for the Root CA key passphrase that this script then needs to sign. The script stops if the Root CA certificate or key is missing, and checks the new certificate against the Root CA with `openssl verify`.

## Deploy to Raspberry Pi
The [deployment/](deployment/) folder contains scripts that run Ansible playbooks against the `calendar_service` host group of your Ansible inventory (`/etc/ansible/hosts`), using the SSH key `$HOME/.ssh/ansible_rsa`. The service runs on the Pi as the `windfire-calendar` systemd service. The scripts work from any folder.
```bash
deployment/deploy.sh [1]          # 1 = Raspberry
deployment/undeploy.sh [1] [-y]   # -y skips the confirmation prompt (not the sudo password)
deployment/deploy.sh --help
```

### What you need before deploying
* Ansible installed locally (`ansible-playbook` on `PATH`) and the SSH key `$HOME/.ssh/ansible_rsa`
* if that key has a passphrase: every script here that runs Ansible loads it into a private `ssh-agent` through `runWithAnsibleSshKey` in [common.sh](common.sh). On macOS it uses Apple's `/usr/bin/ssh-add --apple-use-keychain`, so the passphrase is asked on the first run, saved in your login Keychain and read from there afterwards. Elsewhere it is asked on every run
* the sudo password of user `pi` on the Pi: sudo is not passwordless, so every playbook run asks for it as `BECOME password` ([ansible.cfg](deployment/raspberry/ansible.cfg) sets `become_ask_pass`)
* `rsync` both locally and on the Pi (used by the Ansible `synchronize` module)
* on the Pi: Python 3.11 or later and systemd with `systemd-creds` (systemd 250 or later, e.g. Raspberry Pi OS Bookworm)
* the shared Windfire Root CA in `/etc/windfire/ca/WindfireRootCA.crt` on raspberry02 (`root:root 0644`), installed by `./configure-windfire-infra.sh --tags windfire_ca` in [windfire-raspberry](https://github.com/robipozzi/windfire-raspberry) from `$HOME/opt/windfire/ssl/truststore` (create the CA with `createRootCA.sh` in windfire-security). This deploy never copies a CA certificate: it only checks it
* the windfire-security-client wheel in the `dist` folder of the sibling `windfire-security-client` repository (build it with `./createModule.sh` in that repository). It must hold exactly one `windfire_security_client-*.whl`: `deploy.sh` stops if there is none or more than one, because the Pi installs the single wheel it finds in `/home/pi/dist`
* `app/credentials.json` and `app/token.json` (see [Configure Google Calendar API credentials](#configure-google-calendar-api-credentials); run the app locally once to create `token.json`). Both `deploy.sh` and the playbook stop early if one is missing

The production certificate and key are generated for you if they are missing. Your local `app/.env` is not copied: the Pi gets its own `.env` built from the template.

### What `deploy.sh` does
1. **Pre-flight checks**: checks for `ansible-playbook`, the SSH key, the windfire-security-client wheel and the Google files, and stops with a red error if one is missing. If `windfire-calendar.crt` / `.key` are missing from `$HOME/opt/windfire/ssl/certs/raspberry`, it runs [generateServerCert.sh](app/ssl/generateServerCert.sh): choose **3. Production** when asked.
2. **Windfire Security configuration**: asks once for the server host and port and the service (defaults are the `WINDFIRE_SECURITY_PROD_HOST` and `WINDFIRE_SECURITY_SERVICE` values in your local `app/.env`, and port `8444`; this is the windfire-security server, not Keycloak itself on `8443`).
3. **Playbook**: asks for the `pi` sudo password (`BECOME password`), then runs [windfire-calendar-deploy.yaml](deployment/raspberry/windfire-calendar-deploy.yaml), which uses the shared tasks in [tasks/deploy-app.yaml](deployment/raspberry/tasks/deploy-app.yaml):
   1. creates the `windfire-calendar` system user and group (shell `/usr/sbin/nologin`, no home, no supplementary groups, so not in `sudo`) and gives it traverse-only access (ACL `u:windfire-calendar:--x`) to `/home/pi`, which is `0700`; checks that `/etc/windfire/ca` is `root:root 0755` and holds `WindfireRootCA.crt` as a valid `root:root 0644` certificate, and stops before touching the running service otherwise (run `./configure-windfire-infra.sh --tags windfire_ca` in windfire-raspberry first); then stops the `windfire-calendar` service, and any `calendarApiServer.py` process started by hand
   2. removes and recreates `/home/pi/windfire-calendar`, and copies the `app/` folder (without caches, the local venv, certificates, logs, `.env` and the Google files, which are never copied in plaintext)
   3. builds `app/.env` from [windfire-calendar.env.j2](deployment/raspberry/templates/windfire-calendar.env.j2) with non-secret values only (mode `0600`). It sets `ENFORCE_HTTPS=true`, `ENABLE_API_DOCS=false` (no Swagger UI, ReDoc or OpenAPI document on the Pi) and `CORS_ORIGINS` from `cors_origins` in [config.yaml](deployment/raspberry/conf/config.yaml) (`https://raspberry01:8445`, windfire-ui-react); add any other browser origin there, comma-separated
   4. removes any plaintext `credentials.json` and `token.json` left in `app/` by older deployments, copies the service's own copy of the server certificate (`0444`) and key (`0400`) to `app/ssl` (`0500`), owned by `windfire-calendar`. No CA certificate is copied: the unit's `ROOT_CA_PATH` points at the shared `/etc/windfire/ca/WindfireRootCA.crt`
   5. copies [common.sh](common.sh) and the windfire-security-client `dist` folder (to `/home/pi/dist`), creates the virtual environment and runs `installPrereqs.sh 3` (all as `pi`), then makes `windfire-calendar` the owner of `/home/pi/windfire-calendar` and everything in it
4. **systemd**: removes the obsolete `/etc/credstore.encrypted/windfire-calendar-secrets` left by older deployments, and encrypts with `systemd-creds --with-key=host` your local `app/credentials.json` and `app/token.json` into `/etc/credstore.encrypted/windfire-calendar-google-client` and `windfire-calendar-google-token` (neither is stored in plaintext on the Pi). systemd decrypts them at start into the read-only credentials directory of the service, and the unit points `GOOGLE_CREDENTIALS_FILE` / `GOOGLE_TOKEN_FILE` there. It then installs the unit from [windfire-calendar.service.j2](deployment/raspberry/templates/windfire-calendar.service.j2), which runs the app as `windfire-calendar` (`User=`/`Group=`) inside the sandbox (`ProtectHome=read-only`, not `yes`, because the app lives under `/home/pi`), then enables and starts the service. systemd restarts it 5 seconds after a failure and starts it at boot.
5. **Health check**: waits for port 8443 and calls `https://raspberry02:8443/v1/monitor/health`, checking the certificate against `/etc/windfire/ca/WindfireRootCA.crt`. If the check fails, it prints the last 50 lines of the journal and of the service log, and the deploy fails.

`deploy.sh` prints a green message on success. On any failure it prints a red message and exits with code 1.

[windfire-calendar-full-deploy.yaml](deployment/raspberry/windfire-calendar-full-deploy.yaml) runs the same tasks after updating and upgrading the system packages with apt and installing OpenSSL. `deploy.sh` doesn't run it. To run it, export `WINDFIRE_SECURITY_HOST`, `WINDFIRE_SECURITY_PORT` and `WINDFIRE_SECURITY_SERVICE`, then run `ANSIBLE_CONFIG=raspberry/ansible.cfg ansible-playbook raspberry/windfire-calendar-full-deploy.yaml` from the `deployment/` folder; it asks for the `pi` sudo password too. `WINDFIRE_SECURITY_PORT` defaults to `8444` (windfire-security) if not exported; the playbook stops early if one of the other variables is empty.

Deployment variables (user, folders, certificate names, ports, allowed hosts, log level) are in [deployment/raspberry/conf/config.yaml](deployment/raspberry/conf/config.yaml). `health_check_host` must match the certificate SAN and be listed in `allowed_hosts`.

### Operate the service on the Pi
```bash
sudo systemctl status windfire-calendar
sudo systemctl restart windfire-calendar
sudo systemctl stop windfire-calendar
```
Logs are in `/home/pi/windfire-calendar/app/logs`: `windfire-calendar.log` has the process stdout/stderr, and `windfire_calendar.log` is the application log, rotated daily. `journalctl -u windfire-calendar` shows start, stop and restart events. The `start-apicalendar*.sh` and `stop-apicalendar.sh` scripts are for local development and test only: on the Pi the application folder belongs to the `windfire-calendar` user, so they cannot be run there as `pi`. `undeploy.sh` removes the service, its encrypted credentials, the application folder, the `windfire-calendar` ACL entry on `/home/pi` and the `windfire-calendar` user and group.

The service runs with `GOOGLE_INTERACTIVE_AUTH=false`: it refreshes expired access tokens in memory only and never writes the token back. A redeploy re-encrypts your local `token.json`. If Google revokes the refresh token, the API returns errors and the log says to regenerate the token locally (`cd app && ./run-calendar.sh`) and redeploy.

### Undeploy
`undeploy.sh` asks for confirmation (skip it with `-y`), then runs [windfire-calendar-undeploy.yaml](deployment/raspberry/windfire-calendar-undeploy.yaml), which:
1. stops and disables the `windfire-calendar` service, and stops any `calendarApiServer.py` process started by hand
2. removes the systemd unit and the encrypted credentials (Google OAuth client and token, plus the obsolete secrets file of older deployments), then reloads systemd
3. removes `/home/pi/windfire-calendar`

The shared CA certificates in `/etc/windfire/ca` (owned by windfire-raspberry), the windfire-security-client `dist` folder and `/home/pi/logs` are left in place because other services use them.

> **Note:** the Windfire Security host/port selection requires the windfire-security-client version that honours `WINDFIRE_SECURITY_HOST` / `WINDFIRE_SECURITY_PORT`. Production installs the client wheel from `$HOME/dist`, so rebuild it with `./createModule.sh` in `windfire-security-client` and redeploy after updating the client; older wheels ignore these variables and always use their built-in host for the environment.
>
> **Upgrading an existing checkout:** the `KEYCLOAK_*` keys in `app/.env` are now `WINDFIRE_SECURITY_*`. Rename them to match [app/.env_PLACEHOLDER](app/.env_PLACEHOLDER); the start scripts stop with an error until you do.

## Dependency monitoring and CI
### CI
The badge at the top of this page shows the latest [CI workflow](.github/workflows/ci.yml) run on `main`; click it to see all runs. The workflow runs on every pull request and on every push to `main`.

For `app/` and `test/`, on Python 3.11 (the minor version the Raspberry Pi runs), it:
1. installs `requirements.txt`
2. checks that the sources compile (`python -m compileall`)
3. audits the dependencies for known vulnerabilities (`pip-audit -r requirements.txt`)

On pull requests, the dependency review check also fails if the pull request adds a dependency with a known vulnerability of high or critical severity.

CI does not run [test/test.py](test/test.py), because it needs a running server, and it does not install windfire-security-client, because that module is not on PyPI. Its dependencies are therefore not audited.

### Dependabot
[Dependabot](.github/dependabot.yml) checks `app/requirements.txt`, `test/requirements.txt` and the GitHub Actions used by the workflow every week. Minor and patch updates are grouped into one pull request for each of these three, major updates get their own pull requests, and each of the three has at most 5 version update pull requests open at a time.

To read the alerts, go to the **Security** tab of the repository and open **Dependabot** (https://github.com/robipozzi/windfire-calendar/security/dependabot; you need access to the repository's security alerts). Each alert shows the affected package and file, the severity, the advisory and the first patched version, and links to the Dependabot pull request if there is one.

`app/requirements.txt` and `test/requirements.txt` list the same pins and are updated separately, so update both when you change a version.
