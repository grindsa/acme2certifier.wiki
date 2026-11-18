<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Security break-glass gate (ACME2CERTIFIER_I_KNOW_THE_RISK) -->
<!-- wiki-category: Configuration -->

# Security break-glass gate (`ACME2CERTIFIER_I_KNOW_THE_RISK`)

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

Several `acme_srv.cfg` options disable ACME security controls. Those options are **ignored** unless the process environment acknowledges the risk via:

```text
ACME2CERTIFIER_I_KNOW_THE_RISK=1
```

This is intentional fail-closed behavior for lab/CI/interop testing. **Do not set the variable in production** unless you fully understand every option it unlocks.

Accepted values (case-insensitive): `1`, `true`, `yes`, `on`. Any other value (or unset) leaves the gate closed.

The helper lives in `acme2certifier.acme_srv.helpers.security_gate`. Acknowledgement of active disables is typically logged at `CRITICAL` or `ERROR`.

## Gated options

| Area | Option / behavior | Detail |
| :--- | :--- | :--- |
| `[Nonce]` | `signature_check_disable`, `nonce_check_disable` | [acme_srv.cfg](Configuration-options-for-acme2certifier) |
| `[Challenge]` | `challenge_validation_disable` **without** `forward_address_check` / `reverse_address_check` | [acme_srv.cfg](Configuration-options-for-acme2certifier) — address-check combo allowed without the env |
| `[EABhandler]` | `eabkid_check_disable` | [EAB](External-Account-Binding) |
| `[Trigger]` | `auth_disable` | [Trigger](CA-Trigger) |
| `[Order]` | `tnauthlist_support` (accept unverified tkauth-01) | [TNAuthList](Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges) |
| `[Order]` | `allow_shortname_without_challenge_validation` | [acme_srv.cfg](Configuration-options-for-acme2certifier), [EAB profiling](Enrollment-profiling-via-external-account-binding) |
| `[Order]` | empty `allowed_header_values` (client-selected header params) | [header_info](Pass-Information-from-ACME-Client-to-CA-Handler) |
| `[Authorization]` | full-universe `prevalidated_domainlist=["*"]`, IP `/0` | [Identifier prevalidation](Prevalidated-Domain-IP-Email-List-Features-for-ACME-Authorization) |
| Email hooks | SMTP AUTH over cleartext | [Hooks](Hooks) / `email_hooks` |

Full option text: [acme_srv.cfg reference](Configuration-options-for-acme2certifier).

## Not gated by this env

- **EAB profile** full-universe prevalidation (`["*"]`, `/0`) — operator-controlled profile store; not unlocked by this variable. See [Identifier prevalidation](Prevalidated-Domain-IP-Email-List-Features-for-ACME-Authorization).
- `[Challenge] challenge_validation_disable` **with** `forward_address_check` or `reverse_address_check` (enterprise client-IP binding).
- Scoped prevalidation (`*.example.com`, `10.0.0.0/8`, …).

Setting the env only to enable an EAB-profile edge case also unlocks every row in the table above — prefer fixing the profile instead.

## How to set it (by deployment)

The variable must be present in the **worker process** environment (Apache mod_wsgi, uWSGI, or container entrypoint). A shell `export` in an unrelated session has no effect.

| Deploy | Persist where | Restart |
| :--- | :--- | :--- |
| **Docker Compose** | `environment:` / `docker-compose.override.yml`, or the compose `env_file` (e.g. `data/django.env`) | recreate the service so env is applied |
| **Apache2** (pip / DEB) | `/etc/apache2/envvars` → `export ACME2CERTIFIER_I_KNOW_THE_RISK=1` | `sudo systemctl restart apache2` |
| **Nginx + uWSGI** (pip / DEB / RPM) | `${APP_ROOT}/acme2certifier.ini` → `env = ACME2CERTIFIER_I_KNOW_THE_RISK=1` | `sudo systemctl restart acme2certifier` |
| **systemd** (optional) | unit drop-in `Environment=` or manager `DefaultEnvironment=` | `daemon-reload` + restart the unit that runs the app |
| **Local / pip CLI** | export in the same shell before `runserver` / `a2c-manage` | n/a |

`${APP_ROOT}` is `/var/www/acme2certifier` (Debian/Ubuntu) or `/opt/acme2certifier` (Alma/RHEL). Persistence paths match [Django deployment environment variables](Django-deployment-environment-variables).

### Docker Compose

```yaml
# docker-compose.override.yml (next to examples/Docker/docker-compose.yml)
services:
  acme-srv:
    environment:
      ACME2CERTIFIER_I_KNOW_THE_RISK: "1"
```

```bash
cd examples/Docker
docker compose up -d --force-recreate --no-build
```

Or add `ACME2CERTIFIER_I_KNOW_THE_RISK=1` to the compose `env_file` (default `./data/django.env`) and recreate.

### Apache2 (mod_wsgi)

```bash
# /etc/apache2/envvars
export ACME2CERTIFIER_I_KNOW_THE_RISK=1
sudo systemctl restart apache2
```

On DEB + Apache2 the ACME app runs under `apache2.service` — env must reach that process (not only a separate uWSGI unit).

### Nginx + uWSGI

```ini
# ${APP_ROOT}/acme2certifier.ini
env = ACME2CERTIFIER_I_KNOW_THE_RISK=1
```

```bash
sudo systemctl restart acme2certifier
```

### systemd drop-in (alternative)

```bash
# example: Environment on the uWSGI unit
sudo systemctl edit acme2certifier.service
```

```ini
[Service]
Environment=ACME2CERTIFIER_I_KNOW_THE_RISK=1
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart acme2certifier
```

For Apache2-only layouts, edit `apache2.service` the same way (or use `/etc/apache2/envvars` as above).

### Local development

```bash
export ACME2CERTIFIER_I_KNOW_THE_RISK=1
# then start runserver / pytest as usual — see development.md
```

## Verify

1. Restart (or recreate) so workers pick up the env.
2. Enable a gated option in `acme_srv.cfg` and confirm acknowledgement in the app log (`CRITICAL` / `ERROR` mentioning `ACME2CERTIFIER_I_KNOW_THE_RISK`).
3. Without the env, the same option stays ignored (warning/error that checks remain enabled).

Process check (Linux):

```bash
# uWSGI unit
tr '\0' '\n' < /proc/$(systemctl show -p MainPID --value acme2certifier)/environ \
  | grep '^ACME2CERTIFIER_I_KNOW_THE_RISK='
```

## Related

- [acme_srv.cfg options](Configuration-options-for-acme2certifier)
- [Django deployment environment variables](Django-deployment-environment-variables)
- [Docker](Containerized-installation) / [examples/Docker](Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django)
- [DEB](DEB-Installation-on-Ubuntu-Debian) · [RPM](RPM-Installation-on-AlmaLinux-RHEL-Rocky)
- [Apache2 Ubuntu](Installation-from-PyPI-on-Apache2-Ubuntu) · [Nginx Ubuntu](Installation-on-Nginx-Running-on-Ubuntu-24.04) · [Nginx Alma](Installation-on-NGINX-Running-on-Alma-Linux-9)
- [Development environment](How-to-setup-a-development-environment)
