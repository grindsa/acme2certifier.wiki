<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Logging in acme2certifier -->
<!-- wiki-category: Configuration -->

# Logging in acme2certifier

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

A small guide for destinations, format, ACME problem lines, HTTP edge dumps, and redaction.

Config reference table: [acme_srv.md](Configuration-options-for-acme2certifier) (`Helper` section). Implementation: `acme2certifier/acme_srv/helpers/logging_utils.py`, `Message.prepare_response`.

## Defaults

| Behavior    | Default                                   |
| ----------- | ----------------------------------------- |
| Destination | stderr via `logging.basicConfig`          |
| Level       | `INFO` (`DEFAULT.debug = True` → `DEBUG`) |
| Format      | `%(message)s`                             |
| Syslog      | off until `Helper.syslog_address` is set  |
| File log    | off until `Helper.log_file` is set        |

Stderr always remains. Syslog and file handlers are **additional** destinations when configured.

## Configuration (`[Helper]`)

| Option             | Description                                                                            | Values                                                                                      | Default       |
| ------------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------- |
| `log_format`       | Python logging format string. With OpenTelemetry enabled, also `%(otelTraceID)s` / `%(otelSpanID)s` (zeros when no active span). See [OpenTelemetry](OpenTelemetry-experimental). | [LogRecord attributes](https://docs.python.org/3/library/logging.html#logrecord-attributes) | `%(message)s` |
| `syslog_address`   | Enables syslog when set. Unix socket or `host:port` (UDP)                              | path or `host:port`                                                                         | None          |
| `syslog_facility`  | Facility when syslog is enabled                                                        | e.g. `user`, `daemon`, `local0`                                                             | `user`        |
| `log_file`         | Enables append-only file logging when set                                              | path/file                                                                                   | None          |
| `log_cert_content` | When `True`, keep certificate / chain PEM in edge log dumps (legacy). Default redacts. | True/False                                                                                  | False         |

### Example: local syslog (preferred for rotation)

```ini
[Helper]
log_format: %(asctime)s - acme2certifier - %(levelname)s - %(message)s
syslog_address: /dev/log
# syslog_facility: user
```

### Example: log ↔ trace (OpenTelemetry)

When `[OpenTelemetry] opentelemetry_support` is on, a filter injects `otelTraceID` / `otelSpanID` on every LogRecord (32-/16-hex; all zeros outside a span). Opt in via `log_format`:

```ini
[Helper]
log_format: %(asctime)s trace=%(otelTraceID)s span=%(otelSpanID)s %(levelname)s %(message)s

[OpenTelemetry]
opentelemetry_support: True
endpoint: http://127.0.0.1:4318
metrics_export: False
```

Use `/dev/log` for the local syslog/journald socket. Prefer this when rotation is needed (especially multi-worker WSGI): let rsyslog, syslog-ng, or journald rotate.

### Example: remote syslog (UDP)

```ini
[Helper]
syslog_address: syslog.example.com:514
syslog_facility: local0
```

Python `SysLogHandler` uses **UDP**. The remote listener must accept classic syslog on that port. TCP/TLS syslog is not supported by this option.

### Example: log file

```ini
[Helper]
log_file: /var/log/acme2certifier/acme2certifier.log
```

- Parent directory must already exist and be writable by the service user.
- Plain `FileHandler` (append only); **no in-process rotation**.
- For rotation under multi-worker WSGI, prefer `syslog_address` (or external logrotate on a carefully shared file).

### Example: combined destinations

```ini
[Helper]
log_format: %(asctime)s - acme2certifier - %(levelname)s - %(message)s
syslog_address: /dev/log
log_file: /var/log/acme2certifier/acme2certifier.log
```

All three destinations (stderr, syslog, file) receive the same logger output.

### Redundancy note (stderr + `/dev/log`)

Under **systemd**, stderr is often already captured by journald. Adding `syslog_address: /dev/log` can duplicate events in the journal. Under Apache/nginx/gunicorn that write stderr to a separate app log, syslog is a distinct stream with facility/severity and daemon-managed rotation — usually not redundant.

## What operators see

### ACME problem responses (primary ops signal)

When `Message.prepare_response` builds an ACME problem document (`code >= 400`), it logs **once**:

```text
WARNING: ACME problem code=403 type=urn:ietf:params:acme:error:unauthorized detail=… account=acct-123
ERROR:   ACME problem code=500 type=… detail=… account=None
```

| HTTP code | Level     |
| --------- | --------- |
| 400–499   | `WARNING` |
| ≥ 500     | `ERROR`   |

`detail` is the enriched message (after `Error.enrich_error`). `account=` is set when the call site knows the account name.

This is the greppable line for registration, authn, order, and similar client/server ACME failures that return a problem document.

### HTTP edge dumps (`log_response`)

Django/WSGI views call `log_response` with client address, path, and response dict:

| Outcome                             | Level   | Content                                                                |
| ----------------------------------- | ------- | ---------------------------------------------------------------------- |
| Success (`code` missing or `< 400`) | `INFO`  | Redacted response dump                                                 |
| Failure (`4xx` / `5xx`)             | `DEBUG` | Redacted dump only (avoids duplicating the ACME problem WARNING/ERROR) |

Example success line:

```text
INFO: 203.0.113.1 /acme/neworder {'code': 201, 'header': {'Replay-Nonce': '- modified -'}, 'data': {...}}
```

## Redaction

`log_response` deep-copies the response and redacts before logging:

| Data                                                                            | Redaction                                                   |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `header.Replay-Nonce`                                                           | `- modified -`                                              |
| Challenge `token` / challenge list tokens                                       | `- modified -`                                              |
| Certificate download body (`/acme/cert…` path, or PEM with `BEGIN CERTIFICATE`) | `- certificate -` (unless `Helper.log_cert_content = True`) |

Certificate chains are not written to logs by default. Set `log_cert_content: True` to restore the previous behavior of logging the full PEM body. Client responses are unchanged; only the log copy is sanitized.

## Grep / journalctl examples

```bash
# ACME problem summaries
journalctl -u acme2certifier | grep 'ACME problem'

# Client errors only
grep 'ACME problem code=4' /var/log/acme2certifier/acme2certifier.log

# Server faults
grep 'ACME problem code=5' /var/log/…

# Account-scoped
grep 'account=acct-123' /var/log/…
```

## Related config

| Option  | Section   | Effect on logging                                                              |
| ------- | --------- | ------------------------------------------------------------------------------ |
| `debug` | `DEFAULT` | `True` → logger level `DEBUG` (full edge dumps on failures, verbose internals) |

Other modules may emit their own `ERROR`/`CRITICAL` lines (DB failures, enrollment errors, EAB HMAC failures, etc.) independent of the ACME problem path.

## Related: OpenTelemetry

Logging stays the primary operator signal. Optional **experimental** OTLP export (traces/metrics) is documented in [OpenTelemetry](OpenTelemetry-experimental) and does not replace syslog / ACME problem lines / `cert_operations_log`.
