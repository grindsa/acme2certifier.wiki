<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Hashicorp Vault CA -->
<!-- wiki-category: CA Handlers -->

# Hashicorp Vault PKI CA-handler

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

This CA-handler adds support for certificate management using [Hashicorp Vault's PKI secrets engine](https://developer.hashicorp.com/vault/docs/secrets/pki). It provides methods integrating Vault as a backend for enrollment and revocation operations.

## Prerequisites

- **Hashicorp Vault** installed and running with the PKI secrets engine enabled.
- Vault server must be initialized, unsealed, and accessible from acme2certifier.
- The following Vault configuration items must be set up:
  - PKI secrets engine enabled at the desired path (e.g., `pki` or `pki_int`)
  - Roles and issuers configured for your use case
  - API access token for Vault with sufficient permissions
  - vault PKI needs to return the entire certificate chain (up-to rootca) in its response to an enrollment request.

## Configuration

Add a `[CAhandler]` section to your configuration file (e.g., `acme_srv.cfg`):

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.vault_ca_handler
vault_url = http://vault-server:8200
vault_path = <pki path>
vault_role = <vault-role>
vault_token = <your-vault-token>
issuer_ref = <issuer-id>         # Optional
request_timeout = 20             # Optional, default is 20 seconds
cert_validity_days = 365         # Optional, default is 365 days
ca_bundle = <path>               # CA bundle to verify the certificate presented by Vault server
```

Other configuration options (domain lists, profiles, proxies, etc.) are loaded as in previous handlers.

## Passing a vault-role from client to server

acme2certifier supports the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling), allowing an acme-client to specify a `vault-role` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"vault-role1": "http://foo.bar/vault-role1", "vault-role2": "http://foo.bar/vault-role2", "vault-role3": "http://foo.bar/vault-role3"}
```

Once enabled, a client can specify the cert_profile_name to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego run --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http --profile vault-role1
```

## EAB Profiling

This handler can use the [eab profiling feature](Enrollment-profiling-via-external-account-binding) to allow individual enrollment configuration per acme-account as well as restriction of CN and SANs to be submitted within the CSR. The feature is disabled by default and must be activatedd in `acme_srv.cfg`

To store EAB MAC keys and optional profiling data in HashiCorp Vault or OpenBao (KV v2) instead of a local key file, use the [HashiCorp Vault / OpenBao EAB Handler](HashiCorp-Vault-OpenBao-EAB-Handler). That path is for Vault / OpenBao only; other secret managers are not supported.

```cfg
[EABhandler]
eab_handler_module: acme2certifier.eabhandlers.hashicorp_vault_handler
vault_url: https://vault.example.com:8200
vault_mount: secret
vault_prefix: acme/eab
vault_token_variable: VAULT_TOKEN
eab_profiling: True

[CAhandler]
...
```

Example using a local kid-profile file (regression-test style):

```cfg
[EABhandler]
eab_handler_module: acme2certifier.eabhandlers.kid_profile_handler
key_file: <profile_file>
eab_profiling: True

[CAhandler]
...
```

Below is an example key file used during regression testing:

- ACME clients using `keyid_00` can submit vault-role parameters "clientauth" or "serverauth" as part of an enrollmnet request (see above section)
- ACME clients using `keyid_01` enroll certificates from a different CA (pki-path `pki_alternate`) with the vault-role `vault-alternate`
- ACME clients using `keyid_03` are using a specific list of allowed domains
- ACME clients using `keyid_04` are using the parameters configured in `acme_srv_cfg`

```json
{
  "keyid_00": {
    "hmac": "V2VfbmVlZF9hbm90aGVyX3ZlcnkfX2xvbmdfaG1hY190b19jaGVja19lYWJfZm9yX2tleWlkXzAwX2FzX2xlZ29fZW5mb3JjZXNfYW5faG1hY19sb25nZXJfdGhhbl8yNTZfYml0cw",
    "cahandler": {
      "vault-role": ["clientauth", "serverauth"],
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"]
    }
  },
  "keyid_01": {
    "hmac": "YW5vdXRoZXJfdmVyeV9sb25nX2htYWNfZm9yX2tleWlkXzAxX3doaWNoIHdpbGxfYmUgdXNlZF9kdXJpbmcgcmVncmVzc2lvbg",
    "cahandler": {
      "vault-role": "clientauth_alternate",
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"],
      "ca_name": "pki_alternate"
    }
  },
  "keyid_02": {
    "hmac": "dGhpc19pc19hX3ZlcnlfbG9uZ19obWFjX3RvX21ha2Vfc3VyZV90aGF0X2l0c19tb3JlX3RoYW5fMjU2X2JpdHM",
    "cahandler": {
      "allowed_domainlist": ["www.example.com", "www.example.org"]
    }
  },
  "keyid_03": {
    "hmac": "YW5kX2ZpbmFsbHlfdGhlX2xhc3RfaG1hY19rZXlfd2hpY2hfaXNfbG9uZ2VyX3RoYW5fMjU2X2JpdHNfYW5kX3Nob3VsZF93b3Jr"
  }
}
```

## Notes

- Ensure your Vault token has permissions for PKI operations.
- the [Build your own certificate authority (CA) tutorial](https://developer.hashicorp.com/vault/tutorials/pki/pki-engine) has been used to setup a vault test system. The respective configuration can be found in the [test-workflow](https://github.com/grindsa/acme2certifier/blob/master/.github/actions/wf_specific/vault_ca_handler/vault_prep/action.yml#L109)
