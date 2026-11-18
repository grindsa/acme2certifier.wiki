<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Cloudflare CFSSL -->
<!-- wiki-category: CA Handlers -->

# Connecting to Cloudflare CFSSL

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

This handler enrolls and revokes certificates against [CFSSL](https://github.com/cloudflare/cfssl) `cfssl serve`. CFSSL holds the CA key and signs locally (or forwards to another CFSSL). No extra Python packages are required.

## Prerequisites

- `cfssl serve` reachable from acme2certifier. The listen address inside a container must be `0.0.0.0` (the default is `127.0.0.1`).
- PEM CA certificate and unencrypted CA key passed as `-ca` and `-ca-key`.
- For revocation: `-db-config` pointing at SQLite, Postgres, or MySQL, with the [certdb schema](https://github.com/cloudflare/cfssl/tree/master/certdb) applied. Without that database, enroll still works and revoke fails. `multirootca` has no revoke endpoint.
- Optional signing config (`-config`) with a profile (`expiry`, usages, `auth_key`). Expiry is a Go duration; the finest unit is hours.

The API is `POST /api/v1/cfssl/<endpoint>` and returns `{success, result, errors, messages}`.

## Configuration

```config
[CAhandler]
handler_module: acme2certifier.cahandlers.cfssl_ca_handler
cfssl_url: http://cfssl:8888
profile: server
label:
auth_key:
chain_file:
ca_bundle: True
request_timeout: 20
request_retries: 3
request_retry_backoff: 2
```

- **cfssl_url** – base URL of `cfssl serve` (no `/api/v1/cfssl` suffix)
- **profile** – *optional* – CFSSL signing profile. Empty uses the server default. This is the ACME / header_info / EAB profile field
- **label** – *optional* – signer label for `multirootca`
- **auth_key** – *optional* – hex HMAC key. When set, enroll uses `/authsign` (standard authenticator). `auth_key_variable` reads it from the environment; a configured `auth_key` wins
- **chain_file** – *optional* – PEM file appended after the signer certificate returned by `/info` (typically the root, when CFSSL signs with an intermediate)
- **ca_bundle** – *optional* – trust store for HTTPS (`True` / `False` / PEM path; default `True`)
- **request_timeout** – *optional* – seconds (default `20`)
- **request_retries** / **request_retry_backoff** – *optional* – retries on transient HTTP failures (defaults `3` and `2`)

The handler sends the PKCS#10 CSR and does not set CFSSL `hosts` or `subject`, so the validated CSR subject and SANs are what get signed. Key usage and lifetime come from the CFSSL profile. A profile `name_whitelist`, zlint level, or `ct_log_servers` entry can still reject an issuance ACME already authorized.

`standard-ip` authentication is not supported. It binds the HMAC to the TCP peer address.

## Enrollment and revocation

Enrollment is one synchronous call. `poll` and `trigger` are not used.

The returned bundle is the leaf, the signer certificate from `POST /api/v1/cfssl/info`, then `chain_file` if configured. `bundle: true` on the CFSSL sign request is not used; that flag runs the public-trust bundler.

Revocation posts the certificate serial in decimal, the authority key identifier as lowercase hex without colons, and the ACME reason string (`unspecified`, `keyCompromise`, `superseded`, …) to `/api/v1/cfssl/revoke`.

## Passing a profile from client to server

Configure allowed profiles under `[Order]`. The selected name is sent as the CFSSL `profile`:

```config
[Order]
profiles: {"server": "http://example/profile/server", "client": "http://example/profile/client"}
```

The handler also supports [header_info_list](Pass-Information-from-ACME-Client-to-CA-Handler) (`profile=<name>`) and [EAB profiling](Enrollment-profiling-via-external-account-binding). An EAB `cahandler` block can override `profile`, `label`, `cfssl_url`, or `auth_key`.

## Container

```bash
docker run --rm -p 8888:8888 \
  -v "$PWD":/cfssl \
  cfssl/cfssl:latest \
  serve -address 0.0.0.0 -port 8888 \
  -ca /cfssl/ca.pem -ca-key /cfssl/ca-key.pem \
  -config /cfssl/config.json \
  -db-config /cfssl/db.json
```

`db.json`:

```json
{"driver": "sqlite3", "data_source": "/cfssl/certs.db"}
```

CI starts this service and enrolls through acme2certifier: [`.github/workflows/cahandler-cfssl.yml`](../.github/workflows/cahandler-cfssl.yml).
