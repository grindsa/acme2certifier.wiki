<!-- markdownlint-disable MD013 MD029 -->

<!-- wiki-title: Migrate WSGI to Django -->
<!-- wiki-category: Installation -->

# Migrate WSGI to Django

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
  - [CA Handler for an OpenSSL-based CA Stored on Local File System](CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System)
  - [CA Handler for Digicert CertCentral](CA-Handler-for-Digicert-CertCentral)
  - [CA Handler for EJBCA](CA-Handler-for-EJBCA)
  - [CA Handler for Entrust ECS Enterprise](CA-Handler-for-Entrust-ECS-Enterprise)
  - [CA Handler for HARICA CertManager](CA-Handler-for-HARICA-CertManager)
  - [CA Handler for Insta](CA-Handler-for-Insta)
  - [CA Handler for Microsoft Certification Authority Web Enrollment Service](CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service)
  - [CA Handler for Microsoft ICertPassage Remote Protocol (MS-ICPR)](CA-Handler-for-Microsoft-ICertPassage-Remote-Protocol-MS-ICPR)
  - [CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)](CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE)
  - [CA Handler for NetGuard Certificate Lifecycle Manager](CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager)
  - [CA Handler for NetGuard Certificate Manager and Insta Certifier](CA-Handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier)
  - [CA Handler for OpenXPKI](CA-Handler-for-OpenXPKI)
  - [CA Handler for XCA](CA-Handler-for-XCA)
  - [CA Handler using CMPv2 protocol](CA-Handler-using-CMPv2-protocol)
  - [CA Handler using EST protocol](CA-Handler-using-EST-protocol)
  - [Dogtag CA Handler Documentation](Dogtag-CA-Handler-Documentation)
  - [FreeIPA CA Handler User Documentation](FreeIPA-CA-Handler-User-Documentation)
  - [Hashicorp Vault PKI CA Handler](Hashicorp-Vault-PKI-CA-Handler)
  - [How to Create Your Own CA Handler](How-to-Create-Your-Own-CA-Handler)
  - [SOAP CA Handler Prototype](SOAP-CA-Handler-Prototype)
- **Features**
  - [Asynchronous Mode (`async_mode`) in acme2certifier](Asynchronous-Mode-async_mode-in-acme2certifier)
  - [Dry Run Mode](Dry-Run-Mode)
  - [Enrollment of End-User Certificates according to RFC8823](Enrollment-of-End-User-Certificates-according-to-RFC8823)
  - [Enrollment profiling via external account binding](Enrollment-profiling-via-external-account-binding)
  - [Experimental ACME dns-persist-01 Challenge Support](Experimental-ACME-dns-persist-01-Challenge-Support)
  - [External Account Binding](External-Account-Binding)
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

Use this guide to migrate runtime data from the WSGI SQLite backend (`acme_srv.db`) to the Django ORM backend.

## Prerequisites

- Run `acme2certifier` version **0.45 or newer**.
- Keep the **same a2c version** before and after migration.
- Plan a maintenance window (stop ACME services while exporting/importing).
- Back up configuration (`acme_srv.cfg`), database (`acme_srv.db`), and CA/runtime material before changes.
- **Django env (0.46+):** before manual `a2c-manage` or `a2c-wsgi2django` commands, set `ACME2CERTIFIER_SECRET_KEY` and `ACME2CERTIFIER_ALLOWED_HOSTS` — see **[Django deployment environment variables](Django-deployment-environment-variables)**. Install scripts persist both into uWSGI `acme2certifier.ini` or Apache `/etc/apache2/envvars`; `a2c-schema-update` and `a2c-wsgi2django import`/`check` load them from those files. If you run `a2c-manage migrate` or `loaddata` directly from a shell, export the variables explicitly (or use `a2c-schema-update --mode django` instead of separate migrate + loaddata).

## What Is Migrated

Migrated by `a2c-wsgi2django`:

- ACME runtime entities such as accounts, orders, authorizations, challenges, certificates.
- Optional operational tables used by this deployment (`cliaccount`, `cahandler`, `housekeeping`) when present.

Not migrated:

- Django framework tables (`django_migrations`, auth/session/admin tables).
- Ephemeral runtime artifacts such as nonces (unless explicitly exported/imported by tool options).

## At a Glance Flow

1. Stop ACME writers and confirm a restorable backup exists.
1. Export WSGI SQLite data to a dump file.
1. Switch runtime to Django flavor on the same a2c version (`handler: django`, Django web entry, migrations/status fixture).
1. Import dump into Django backend.
1. Run consistency check, then restart services and verify renewal.

Run exact commands only from the channel-specific sections below.

## pip Migration (Apache/Nginx)

Typical root: `/var/www/acme2certifier`.

1. Stop apache2/nginx + uWSGI/mod_wsgi for ACME service.

1. Back up:

   - `/var/www/acme2certifier/acme_srv.cfg`
   - `/var/www/acme2certifier/acme_srv.db`
   - custom handlers/settings under deploy root

1. Export:

   ```bash
   export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
   /var/www/acme2certifier/venv/bin/a2c-wsgi2django export \
     --db /var/www/acme2certifier/acme_srv.db \
     --out /var/www/acme2certifier/dump.json
   ```

1. Switch web entry to Django:

   - Apache: deploy the packaged Django vhost example from `$SHARE/apache2/` and ensure it points to `acme2certifier.django_project.wsgi.application`
   - Nginx/uWSGI: deploy the packaged Nginx/uWSGI examples from `$SHARE/nginx/` and set uWSGI `module = acme2certifier.django_project.wsgi:application`
   - For pip installs, resolve `SHARE` from the installed package (as in install guides), for example:

   ```bash
   SHARE=$(/var/www/acme2certifier/venv/bin/python -c \
     "import acme2certifier.share as s, pathlib; print(pathlib.Path(s.__file__).parent)")
   ```

1. Set config and migrate:

   ```bash
   export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
   sed -i 's/^handler:.*/handler: django/' /var/www/acme2certifier/acme_srv.cfg
   /var/www/acme2certifier/venv/bin/a2c-manage migrate
   /var/www/acme2certifier/venv/bin/a2c-manage loaddata status
   ```

1. Import + check:

   ```bash
   /var/www/acme2certifier/venv/bin/a2c-wsgi2django import \
     --dump /var/www/acme2certifier/dump.json --wipe
   /var/www/acme2certifier/venv/bin/a2c-wsgi2django check \
     --dump /var/www/acme2certifier/dump.json
   ```

1. Restart services, then verify:

   ```bash
   curl -sS http://127.0.0.1/directory
   ```

## DEB Migration

Typical root: `/var/www/acme2certifier`.

1. Stop services and back up cfg/db/runtime files.

1. Export:

   ```bash
   export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
   a2c-wsgi2django export \
     --db /var/www/acme2certifier/acme_srv.db \
     --out /var/www/acme2certifier/dump.json
   ```

1. Switch deployment mode to Django:

   ```bash
   sudo ./examples/install_scripts/a2c-deb.sh \
     --deb ./acme2certifier_<version>-1_all.deb \
     --mode django \
     --webserver apache2
   ```

1. Ensure `/var/www/acme2certifier/acme_srv.cfg` has:

   - `[DBhandler] handler: django`
   - `*_module` keys for CA/EAB/hooks

1. Apply schema and status fixture:

   ```bash
   export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
   sudo -E a2c-manage migrate
   sudo -E a2c-manage loaddata status
   ```

1. Import + check:

   ```bash
   sudo -E a2c-wsgi2django import --dump /var/www/acme2certifier/dump.json --wipe
   sudo -E a2c-wsgi2django check --dump /var/www/acme2certifier/dump.json
   ```

1. Restart services and verify `/directory`.

## RPM Migration

Typical root: `/opt/acme2certifier`.

1. Stop services and back up cfg/db/runtime files.

1. Export:

   ```bash
   export ACME_SRV_CONFIGFILE=/opt/acme2certifier/acme_srv.cfg
   export PYTHONPATH=/opt/acme2certifier
   a2c-wsgi2django export \
     --db /opt/acme2certifier/acme_srv.db \
     --out /opt/acme2certifier/dump.json
   ```

1. Switch deployment mode to Django:

   ```bash
   sudo ./examples/install_scripts/a2c-rpm.sh \
     --rpm ./acme2certifier-<version>-1.0.noarch.rpm \
     --mode django
   ```

1. Ensure `/opt/acme2certifier/acme_srv.cfg` has:

   - `[DBhandler] handler: django`
   - `*_module` keys for CA/EAB/hooks

1. Apply schema and status fixture:

   ```bash
   export ACME_SRV_CONFIGFILE=/opt/acme2certifier/acme_srv.cfg
   export PYTHONPATH=/opt/acme2certifier
   sudo -E a2c-manage migrate
   sudo -E a2c-manage loaddata status
   ```

1. Import + check:

   ```bash
   sudo -E a2c-wsgi2django import --dump /opt/acme2certifier/dump.json --wipe
   sudo -E a2c-wsgi2django check --dump /opt/acme2certifier/dump.json
   ```

1. Restart services and verify `/directory`.

## Docker Migration

Use matching web stack tags; do not switch only `handler:` in cfg.

1. Stop/quiet writers and back up the full mounted volume.

1. Export from current `*-wsgi` runtime:

   ```bash
   docker compose exec <service> a2c-wsgi2django export \
     --db /var/www/acme2certifier/volume/acme_srv.db \
     --out /var/www/acme2certifier/volume/dump.json
   ```

1. Update image tag from `*-wsgi` to matching `*-django` variant.

1. In volume config:

   - set `volume/acme_srv.cfg` to `[DBhandler] handler: django`
   - ensure `volume/settings.py` references `acme2certifier.django_app.apps.AcmeSrvConfig`

1. Recreate container and run Django schema setup if needed:

   ```bash
   docker compose pull
   docker compose up -d --force-recreate
   docker compose exec <service> a2c-manage migrate
   docker compose exec <service> a2c-manage loaddata status
   ```

1. Import + check:

   ```bash
   docker compose exec <service> a2c-wsgi2django import \
     --dump /var/www/acme2certifier/volume/dump.json --wipe
   docker compose exec <service> a2c-wsgi2django check \
     --dump /var/www/acme2certifier/volume/dump.json
   ```

1. Verify endpoint:

   ```bash
   curl -sS http://127.0.0.1:<host-port>/directory
   ```

For Docker stack background and image/tag behavior, see [Containerized installation](Containerized-installation).

## Post-Migration Cleanup

After successful migration and at least one confirmed renewal cycle:

1. Keep `acme_srv.cfg` (required runtime config). Do not delete it.
1. Archive migration artifacts (`dump.json`, migration logs) into your ops backup location.
1. Move old WSGI SQLite DB out of active path (for example `acme_srv.db.pre-django`) or keep it in backup storage only.
1. Remove obsolete WSGI-only web entry files/config snippets from active sites config (keep a copy in backup/history).
1. Update operational runbooks and alerts to treat Django (`handler: django`) as the production baseline (health checks, restore steps, and log triage).

## Rollback

If migration fails:

1. Stop current services/containers.
1. Restore backed-up `acme_srv.cfg`, database, and runtime material.
1. Restore previous WSGI deployment flavor:
   - pip/deb/rpm: WSGI web entry + `[DBhandler] handler: wsgi`
   - docker: previous `*-wsgi` image tag plus original volume content
1. Start services and verify `/directory`.

## Troubleshooting

- Safety flags:
  - `wipe` requires `--yes`.
  - `import --dry-run` validates and prints counts without writing.
  - `-v` / `--verbose` logs export/import/check progress to stderr.
- `Value too long` during import:
  - inspect overlong values in source data (common: account contact, housekeeping values), fix source or prune value, export again.
- Import refused because DB is not empty:
  - re-run with `--wipe` (or manually clear target data if policy requires).
- Django startup/migration errors:
  - verify Django WSGI module path and settings (`INSTALLED_APPS`, `ROOT_URLCONF`, `WSGI_APPLICATION`).
- `ImproperlyConfigured: ACME2CERTIFIER_SECRET_KEY`:
  - export `ACME2CERTIFIER_SECRET_KEY` (e.g. via `a2c-django-secret-keygen`) and `ACME2CERTIFIER_ALLOWED_HOSTS` before `a2c-manage`; or run `a2c-schema-update --mode django` / use install-script persistence — see [Prerequisites](#prerequisites) and [Django deployment environment variables](Django-deployment-environment-variables).
- Docker runs wrong backend after migration:
  - ensure both image tag (`*-django`) and cfg (`handler: django`) match.
