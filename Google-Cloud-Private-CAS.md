
<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Google Cloud Private CAS -->
<!-- wiki-category: CA Handlers -->

# Google Cloud Private CAS handler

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

## Status

This handler is **experimental**. Development and automated tests use the in-repo **Mocked Private CAS REST server** ([`examples/Docker/google_privateca`](../examples/Docker/google_privateca/)); it has **not** been validated against a real Google Cloud Certificate Authority Service deployment by the maintainer.

Real-world testers are highly welcome — please report success, failures, and configuration notes via [GitHub Issues](https://github.com/grindsa/acme2certifier/issues/new) or a pull request.

The mock implements the enrollment/revoke subset of Google’s public REST reference:

- [Certificate Authority Service REST overview](https://cloud.google.com/certificate-authority-service/docs/reference/rest)
- [certificates create / get / list / revoke](https://cloud.google.com/certificate-authority-service/docs/reference/rest/v1/projects.locations.caPools.certificates)

## Private CAS vs Public CA (do not confuse)

| Product | ACME? | Role for acme2certifier |
| --- | --- | --- |
| **Certificate Authority Service (Private CAS)** | No native ACME on private pools | This handler — REST enroll/revoke against a CA pool |
| **Certificate Manager Public CA / Google Trust Services** | Yes (ACME + EAB) | Different product; use a generic ACME client or [`acme_ca_handler`](ACME-CA-Handler), not this handler |

## Overview

This CA handler enrolls and revokes certificates via [Google Cloud Certificate Authority Service](https://cloud.google.com/certificate-authority-service/docs) using the Private CAS HTTPS JSON API (`CreateCertificate`, `GetCertificate`, `ListCertificates`, `RevokeCertificate`) with a Bearer token.

Transport is plain `requests` (same idea as the AWS PCA handler). Real GCP auth uses optional `google-auth` (`pip install 'acme2certifier[gcp]'`). Create is synchronous: the response includes `pemCertificate` and `pemCertificateChain` (issuer→root).

## Prerequisites

- A Private CAS **CA pool** (and issuing CA) — or the local mock
- For real GCP: a service account (or ADC) with permissions such as:
  - `privateca.certificates.create`
  - `privateca.certificates.get`
  - `privateca.certificates.list` (revocation looks up by serial)
  - `privateca.certificates.update` (revoke)
  - `privateca.certificateAuthorities.get` (optional `handler_check`)
- For real GCP auth: `acme2certifier[gcp]` / `google-auth`

There is no free LocalStack-like stand-in from Google. Live E2E needs trial credits or a paid DevOps-tier CA. Console “test certificate issuance” is not usable for a2c.

## Configuration

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.google_cas_ca_handler
project: my-gcp-project
location: europe-west1
ca_pool: my-pool
# issuing_certificate_authority_id: my-ca
# certificate_template: projects/.../locations/.../certificateTemplates/...
lifetime_days: 365
# endpoint_url: https://google-cas-mock:8080
# access_token: ...
# credentials_file: /path/to/sa.json
# credentials_file_variable: GOOGLE_APPLICATION_CREDENTIALS
# ca_bundle: /path/to/custom-ca.pem
# verify: True
# request_timeout: 60
```

| Parameter                                        | Required | Description                                                                                                                         |
| ------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `project` / `location` / `ca_pool`               | yes      | Pool identity. `ca_pool` may be the pool id or a full `projects/.../caPools/...` name (if full name, project/location are optional) |
| `issuing_certificate_authority_id`               | no       | Pin issuance to a CA in the pool (query `issuingCertificateAuthorityId`)                                                            |
| `certificate_template`                           | no       | Optional CertificateTemplate resource name; EAB/profile mapping field                                                               |
| `lifetime_days`                                  | no       | End-entity lifetime in days (default `365`) → API `lifetime` Duration                                                               |
| `endpoint_url`                                   | no       | Mock / custom base URL; with no explicit creds uses a placeholder Bearer (no `google-auth`)                                         |
| `access_token` / `access_token_variable`         | no       | Explicit Bearer (wins over file / ADC)                                                                                              |
| `credentials_file` / `credentials_file_variable` | no       | Path to a service account JSON key file                                                                                             |
| `ca_bundle`                                      | no       | TLS trust for HTTPS: PEM path, `True` (system trust, default), or `False` (disable verification)                                    |
| `verify`                                         | no       | Set `False` to disable TLS certificate verification (default `True`). Prefer `ca_bundle` over disabling verify                      |
| `request_timeout` / `request_retries`            | no       | HTTP timeout / retry on 429/5xx                                                                                                     |

Credential precedence: `access_token` → `credentials_file` → ADC (`google.auth.default`). With `endpoint_url` and no explicit credentials, a placeholder Bearer is used (local mock).

After config load, `GOOGLE_APPLICATION_CREDENTIALS` is used if `credentials_file` is unset; `GOOGLE_CAS_ACCESS_TOKEN` if `access_token` is unset.

## Service account JSON (`sa.json`)

For real Private CAS (or to exercise `google-auth` against the mock via [`check_auth.py`](../examples/Docker/google_privateca/check_auth.py)), point `credentials_file` at a **Google Cloud service account key** JSON downloaded from IAM → Service account → Keys → Create key (JSON).

Typical contents:

```json
{
  "type": "service_account",
  "project_id": "your-gcp-project",
  "private_key_id": "…",
  "private_key": "-----BEGIN PRIVATE KEY-----\n…\n-----END PRIVATE KEY-----\n",
  "client_email": "name@your-gcp-project.iam.gserviceaccount.com",
  "client_id": "…",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/…",
  "universe_domain": "googleapis.com"
}
```

The handler (via `google-auth`) uses this file to mint an OAuth Bearer token for scope `https://www.googleapis.com/auth/cloud-platform`. Required fields in practice: `type` = `service_account`, `client_email`, `private_key`, plus the usual Google-filled URIs.

Example:

```ini
credentials_file: /path/to/sa.json
# or
credentials_file_variable: GOOGLE_APPLICATION_CREDENTIALS
```

Do **not** commit `sa.json` to git. For the local mock with only `endpoint_url`, this file is not required.

## TLS to the API / mock

Private CAS and the mock may be reached over HTTPS. Use:

- `ca_bundle` — PEM trust bundle for the server certificate
- `verify: False` — disable server-cert checking (MITM risk; the handler logs a warning)

Prefer `ca_bundle` over turning verification off.

## Local development / testing

CI: [`.github/workflows/cahandler-google-cas.yml`](../.github/workflows/cahandler-google-cas.yml) — lean nginx/wsgi container smoke against the in-repo mock (`mock_prep` + enroll/revoke).

Mock server (HTTP or HTTPS) and curl examples: [`examples/Docker/google_privateca/README.md`](Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django).

Example mock-backed config:

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.google_cas_ca_handler
project: demo
location: europe-west1
ca_pool: demo-pool
issuing_certificate_authority_id: mock-issuing-ca
endpoint_url: https://192.168.64.3:8080
lifetime_days: 30
ca_bundle: False
```

## ACME profiles / EAB

`certificate_template` can be overridden via EAB profiling / ACME profiles using the mapping field `certificate_template`.

## Revocation

ACME revocation supplies the certificate; the handler parses the serial, lists certificates with a serial filter, then calls `:revoke` with a mapped `RevocationReason` (`KEY_COMPROMISE`, …). CRL/OCSP publication depends on the pool’s Private CAS revocation settings.
