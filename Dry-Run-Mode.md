<!-- markdownlint-disable  MD013 -->

<!-- wiki-title: Dry Run Mode -->
<!-- wiki-category: Features -->

# Dry Run Mode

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

## Overview

The **dry run mode** is a simulation feature that allows operators and ACME clients to test their certificate enrollment workflow without actually issuing certificates or storing anything in the CA or the database.

When dry run mode is active, acme2certifier performs the full ACME protocol flow — including order creation, domain authorization, and CSR validation — but **stops before contacting the CA** and returns an error response instead of a certificate. This makes it easy to verify that clients, profiles, and domain configurations are correct without generating real certificates.

Typical use cases include:

- Validating ACME client configuration during onboarding
- Testing that a custom profile or domain policy is accepted
- Verifying end-to-end connectivity and protocol compliance in a staging environment
- Allowing ACME clients to self-test without requesting a real certificate

______________________________________________________________________

## How It Works

When an ACME client submits a certificate order and the dry run mode is enabled (globally or via profile), the following happens:

- The order is created and authorizations are issued normally.
- The client completes the ACME challenges normally.
- The CSR is submitted and validated (domain names, SANs, profile, etc.) normally.
- **Instead of forwarding the CSR to the CA**, acme2certifier returns an `unauthorized` error with the detail message:

```log
Dry run mode - enrollment and certificate issuance skipped
```

- No certificate is stored in the database and nothing is sent to the CA backend.

The full ACME protocol exchange succeeds up to the finalization step, so any errors detected before that point (e.g. invalid CSR, unknown profile, domain not allowed) are reported as usual.

______________________________________________________________________

## Configuration

Dry run mode is configured in `acme_srv.cfg` under the `[DEFAULT]` section.

### Option 1 – Global dry run (all requests)

Set `dryrun = True` to enable dry run mode for **every** certificate enrollment request, regardless of client or profile:

```ini
[DEFAULT]
dryrun = True
```

All enrollment requests will be intercepted after CSR validation and return the dry run error. No certificates will be issued.

To disable dry run mode, set the option to `False` (the default):

```ini
[DEFAULT]
dryrun = False
```

### Option 2 – Profile-based dry run (per-request control)

Set `dryrun = profile` to activate dry run mode only when an ACME client includes a specific **ACME profile** in its order request (as defined in [draft-aaron-acme-profiles](https://datatracker.ietf.org/doc/draft-aaron-acme-profiles/)).

You must also specify the profile name that triggers dry run mode using the `dryrun_profile` parameter:

```ini
[DEFAULT]
dryrun = profile
dryrun_profile = dry-run
```

With this configuration:

- Requests that include the profile `dry-run` are processed in dry run mode — the CSR is validated but no certificate is issued.
- Requests that include any other profile, or no profile at all, are processed normally and receive real certificates.

> **Note:** If `dryrun = profile` is set but `dryrun_profile` is missing or empty, acme2certifier will log a warning:
>
> ```log
> Dryrun profile name not set in configuration, please set dryrun_profile parameter
> ```
>
> Dry run mode will not be activated for any request in this case.

______________________________________________________________________

## Configuration Reference

The following parameters are available in the `[DEFAULT]` section of `acme_srv.cfg`:

| Parameter        | Description                                                                                                                                                                      | Values              | Default |
| :--------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------ | :------ |
| `dryrun`         | Enables dry run mode. `True` activates it globally. `profile` activates it only when the ACME client submits the profile name defined by `dryrun_profile`. `False` disables it. | `True`/`False`/`profile` | `False` |
| `dryrun_profile` | The ACME profile name that triggers dry run mode. Only evaluated when `dryrun = profile`.                                                                                        | string              | (none)  |

______________________________________________________________________

## Example Configurations

### Always-on dry run (testing / staging environment)

```ini
[DEFAULT]
dryrun = True
```

All clients that connect to this acme2certifier instance will never receive a real certificate. The full ACME exchange is simulated.

### Client-controlled dry run via profile

```ini
[DEFAULT]
dryrun = profile
dryrun_profile = dry-run
```

ACME clients can trigger a dry run by requesting the profile `dry-run` in their order. Clients that do not send this profile receive real certificates.

Example using [lego](https://go-acme.github.io/lego/):

```bash
# Dry run request – no certificate issued
lego --server https://acme-srv --email user@example.com \
     -d example.com --http run --profile dry-run

# Normal request – real certificate issued
lego --server https://acme-srv --email user@example.com \
     -d example.com --http run
```

______________________________________________________________________

The following log entries can help confirm that dry run mode is working as expected:

| Log message | Meaning |
| :---------- | :------ |
| `Helper.config_dryrun_load() ended with: True/None` | Global dry run mode is enabled. |
| `Certificate._validate_csr_against_order(): enabling dryrun mode for profile: <name>` | Profile-based dry run has been triggered for this request. |
| `Dry run mode enabled - skipping enrollment and certificate issuance` | The enrollment step has been skipped for this request. |
| `Dryrun profile name not set in configuration, please set dryrun_profile parameter` | `dryrun = profile` is configured but `dryrun_profile` is missing. |
