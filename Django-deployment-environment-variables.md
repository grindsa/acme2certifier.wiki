<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Django deployment environment variables -->
<!-- wiki-category: Installation -->

# Django deployment environment variables

**Navigation**

- [Home](Home)
- **Installation**
  - [Containerized installation](Containerized-installation)
  - [Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django](Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django)
  - [DEB Installation on Ubuntu / Debian](DEB-Installation-on-Ubuntu-Debian)
  - [Django deployment environment variables](Django-deployment-environment-variables)
  - [Installation from PyPI on Apache2 (Ubuntu)](Installation-from-PyPI-on-Apache2-Ubuntu)
  - [Installation on NGINX Running on Alma Linux 9](Installation-on-NGINX-Running-on-Alma-Linux-9)
  - [Installation on Nginx Running on Ubuntu 24.04](Installation-on-Nginx-Running-on-Ubuntu-24.04)
  - [Manual Installation Guide for acme2certifier](Manual-Installation-Guide-for-acme2certifier)
  - [Migrate WSGI to Django](Migrate-WSGI-to-Django)
  - [RPM Installation on AlmaLinux / RHEL / Rocky](RPM-Installation-on-AlmaLinux-RHEL-Rocky)
  - [Upgrading acme2certifier](Upgrading-acme2certifier)
  - [Using cert manager to enroll certificate in Kubernetes environments](Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments)
- **High Availability**
  - [How to build an acme2certifier cluster on Alma Linux 9](How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9)
  - [How to build an acme2certifier cluster on Ubuntu 24.04](How-to-build-an-acme2certifier-cluster-on-Ubuntu-24.04)
- **CA Handlers**
  - [ACME CA Handler](ACME-CA-Handler)
  - [CA Handler for AWS Private CA (ACM PCA) handler](CA-Handler-for-AWS-Private-CA-ACM-PCA-handler)
  - [CA Handler for NetGuard Certificate Manager and Insta Certifier](CA-Handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier)
  - [Cloudflare CFSSL](Cloudflare-CFSSL)
  - [Digicert CertCentral](Digicert-CertCentral)
  - [Dogtag CA](Dogtag-CA)
  - [EJBCA / Keyfactor](EJBCA-Keyfactor)
  - [Entrust ECS Enterprise](Entrust-ECS-Enterprise)
  - [FreeIPA CA](FreeIPA-CA)
  - [Generic CMPv2 protocol Handler](Generic-CMPv2-protocol-Handler)
  - [Generic EST protocol handler](Generic-EST-protocol-handler)
  - [Google Cloud Private CAS](Google-Cloud-Private-CAS)
  - [HARICA CertManager](HARICA-CertManager)
  - [Hashicorp Vault CA](Hashicorp-Vault-CA)
  - [How to Create Your Own CA Handler](How-to-Create-Your-Own-CA-Handler)
  - [Insta ActiveCMS](Insta-ActiveCMS)
  - [Microsoft CEP/CES (MS-XCEP / MS-WSTEP)](Microsoft-CEP-CES-MS-XCEP-MS-WSTEP)
  - [Microsoft Certification Authority Web Enrollment Service](Microsoft-Certification-Authority-Web-Enrollment-Service)
  - [Microsoft ICertPassage Remote Protocol (MS-ICPR)](Microsoft-ICertPassage-Remote-Protocol-MS-ICPR)
  - [Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)](Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE)
  - [NetGuard Certificate Lifecycle Manager](NetGuard-Certificate-Lifecycle-Manager)
  - [OpenSSL-based CA Stored on Local File System](OpenSSL-based-CA-Stored-on-Local-File-System)
  - [OpenXPKI CA](OpenXPKI-CA)
  - [SOAP CA Handler Prototype](SOAP-CA-Handler-Prototype)
  - [XCA](XCA)
  - [XiPKI CA](XiPKI-CA)
- **Features**
  - [Asynchronous Mode (`async_mode`) in acme2certifier](Asynchronous-Mode-async_mode-in-acme2certifier)
  - [Dry Run Mode](Dry-Run-Mode)
  - [Enrollment of End-User Certificates according to RFC8823](Enrollment-of-End-User-Certificates-according-to-RFC8823)
  - [Enrollment profiling via external account binding](Enrollment-profiling-via-external-account-binding)
  - [Experimental ACME dns-persist-01 Challenge Support](Experimental-ACME-dns-persist-01-Challenge-Support)
  - [External Account Binding](External-Account-Binding)
  - [HashiCorp Vault / OpenBao EAB Handler](HashiCorp-Vault-OpenBao-EAB-Handler)
  - [Hooks](Hooks)
  - [Multi-CAhandler configuration](Multi-CAhandler-configuration)
  - [Pass Information from ACME Client to CA Handler](Pass-Information-from-ACME-Client-to-CA-Handler)
  - [Prevalidated Domain/IP/Email List Features for ACME Authorization](Prevalidated-Domain-IP-Email-List-Features-for-ACME-Authorization)
  - [Proxy Support in acme2certifier](Proxy-Support-in-acme2certifier)
  - [Support for ACME profiling](Support-for-ACME-profiling)
  - [Support for External Databases](Support-for-External-Databases)
  - [Support for TNAuthList Identifier and tkauth-01 Challenges](Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges)
- **Configuration**
  - [Certificate chain rewrite](Certificate-chain-rewrite)
  - [Configuration options for acme2certifier](Configuration-options-for-acme2certifier)
  - [Example commands for acme clients](Example-commands-for-acme-clients)
  - [Logging in acme2certifier](Logging-in-acme2certifier)
  - [OpenTelemetry (experimental)](OpenTelemetry-experimental)
  - [Security break-glass gate (ACME2CERTIFIER_I_KNOW_THE_RISK)](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK)
- **Operations**
  - [CA Polling to Check Pending Enrollment Requests](CA-Polling-to-Check-Pending-Enrollment-Requests)
  - [CA Trigger](CA-Trigger)
  - [Reporting and Housekeeping](Reporting-and-Housekeeping)
- **Development**
  - [How to contribute to this project](How-to-contribute-to-this-project)
- **Other**
  - [How to setup a development environment](How-to-setup-a-development-environment)
  - [OSS-Fuzz eligibility — acme2certifier](OSS-Fuzz-eligibility-acme2certifier)

---

When `[DBhandler] handler: django`, Django uses `acme2certifier.django_project.settings`, which reads **`ACME2CERTIFIER_*`** environment variables at worker startup.

## Variables

| Variable | Required | Notes |
| --- | --- | --- |
| `ACME2CERTIFIER_SECRET_KEY` | yes (production) | Install scripts generate one via `a2c-django-secret-keygen` when unset and persist it. |
| `ACME2CERTIFIER_ALLOWED_HOSTS` | recommended | Comma-separated hostnames/IPs Django accepts in the `Host` header. Default without override: `127.0.0.1,localhost`. When `[DEFAULT] server_name` is set in `acme_srv.cfg`, that hostname is merged into `ALLOWED_HOSTS` at worker startup (see below). |
| `ACME2CERTIFIER_BASE_DIR` | no | Application root (default `/var/www/acme2certifier` or `/opt/acme2certifier`). |
| `ACME2CERTIFIER_DEBUG` | no | Set to `1` for local development only (Django `DEBUG`). ACME Helper debug uses this only when `[DEFAULT] debug` is unset in `acme_srv.cfg`; an explicit cfg value always wins. |
| `ACME2CERTIFIER_DATABASE_URL` | no | Django `DATABASES['default']` as a URI (`sqlite:////path`, `mysql://…`, `postgres://…`, `mssql://…`). Unset → SQLite `$ACME2CERTIFIER_BASE_DIR/db.sqlite3`. MySQL TLS: `?ca=/path/to/db-ca.pem`. Postgres TLS: `?sslmode=verify-ca&sslrootcert=/path`. Optional `$ACME2CERTIFIER_BASE_DIR/.env` (process env wins). |

MySQL / external DB templates: [`examples/django/settings.py`](../examples/django/settings.py) (honors `ACME2CERTIFIER_DATABASE_URL` when set).

### `server_name` from `acme_srv.cfg`

When `[DEFAULT] server_name` is configured in `acme_srv.cfg` (or YAML equivalent), Django merges that hostname into `ALLOWED_HOSTS` at worker startup. This uses the same config file resolution as the ACME stack (`ACME_SRV_CONFIGFILE` or default search paths). Use `ACME2CERTIFIER_ALLOWED_HOSTS` for additional hosts such as `127.0.0.1` for local health checks; both sources are combined without duplicates.

## Set at install time (recommended)

Export hostnames **before** running an install script. The script writes them into the web-server config and restarts services:

```bash
export ACME2CERTIFIER_ALLOWED_HOSTS="acme.example.com,127.0.0.1"
./examples/install_scripts/a2c-ubuntu-apache2.sh --mode django
# or: a2c-ubuntu-nginx.sh, a2c-rel-nginx.sh, a2c-deb.sh, a2c-rpm.sh
```

`ACME2CERTIFIER_SECRET_KEY` is generated automatically when not already set.

## Where values are persisted (by web server)

| Web server | File | Format | Restart after edit |
| --- | --- | --- | --- |
| **Apache2** (mod_wsgi) | `/etc/apache2/envvars` | `export ACME2CERTIFIER_ALLOWED_HOSTS=…` | `sudo systemctl restart apache2` |
| **Nginx** (uWSGI) | `${APP_ROOT}/acme2certifier.ini` | `env = ACME2CERTIFIER_ALLOWED_HOSTS="…"` | `sudo systemctl restart acme2certifier` |

`${APP_ROOT}` is `/var/www/acme2certifier` (Debian/Ubuntu pip/DEB) or `/opt/acme2certifier` (Alma/RHEL pip/RPM).

Install scripts that persist Django env vars when set at install time:

| Script | Apache2 → envvars | Nginx → uWSGI ini |
| --- | --- | --- |
| [`a2c-ubuntu-apache2.sh`](../examples/install_scripts/a2c-ubuntu-apache2.sh) | yes | — |
| [`a2c-ubuntu-nginx.sh`](../examples/install_scripts/a2c-ubuntu-nginx.sh) | — | yes |
| [`a2c-rel-nginx.sh`](../examples/install_scripts/a2c-rel-nginx.sh) | — | yes |
| [`a2c-deb.sh`](../examples/install_scripts/a2c-deb.sh) | yes (`--webserver apache2`) | yes (`--webserver nginx`) |
| [`a2c-rpm.sh`](../examples/install_scripts/a2c-rpm.sh) | — | yes |

## Post-install / manual changes

Do **not** rely on editing `settings.py` in the venv for production hostnames — change the persisted file for your web server and restart.

### Apache2

Append or update lines in `/etc/apache2/envvars` (Ubuntu’s mod_wsgi does not support `WSGIDaemonProcess environ=`):

```bash
export ACME2CERTIFIER_SECRET_KEY='…'
export ACME2CERTIFIER_ALLOWED_HOSTS=acme.example.com,127.0.0.1
sudo systemctl restart apache2
```

### Nginx + uWSGI

Add or update `env =` lines in `${APP_ROOT}/acme2certifier.ini`:

```ini
env = ACME2CERTIFIER_SECRET_KEY="…"
env = ACME2CERTIFIER_ALLOWED_HOSTS="acme.example.com,127.0.0.1"
```

Then:

```bash
sudo systemctl restart acme2certifier
```

## CLI and migration tools

- **`a2c-manage`** (one-off shell): export `ACME2CERTIFIER_SECRET_KEY`, `ACME2CERTIFIER_ALLOWED_HOSTS`, and `ACME2CERTIFIER_DATABASE_URL` in the same shell, or use **`a2c-schema-update --mode django`** instead of separate migrate + loaddata.
- **`a2c-wsgi2django`** `import` / `check` and **`a2c-schema-update`**: load `ACME2CERTIFIER_*` from uWSGI ini or Apache envvars when unset in the environment.

## Related

- [Security break-glass gate (`ACME2CERTIFIER_I_KNOW_THE_RISK`)](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK)
- [Migrate WSGI to Django](Migrate-WSGI-to-Django)
- [PyPI + Apache2 (Ubuntu)](Installation-from-PyPI-on-Apache2-Ubuntu)
- [PyPI + Nginx (Ubuntu)](Installation-on-Nginx-Running-on-Ubuntu-24.04)
- [PyPI + Nginx (Alma / RHEL)](Installation-on-NGINX-Running-on-Alma-Linux-9)
- [DEB package](DEB-Installation-on-Ubuntu-Debian)
- [RPM package](RPM-Installation-on-AlmaLinux-RHEL-Rocky)
- [Support for External Databases](Support-for-External-Databases)
