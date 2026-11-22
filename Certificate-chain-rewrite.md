<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Certificate chain rewrite -->
<!-- wiki-category: Configuration -->

# Rewriting the certificate chain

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

Some CAs (for example EJBCA) return a full chain including the self-signed trust anchor. RFC 8555 [`application/pem-certificate-chain`](https://www.rfc-editor.org/rfc/rfc8555.html#section-9.1) allows that root to be omitted: clients that can validate the chain already have it in their trust store. The same RFC says each following certificate SHOULD certify the previous one, which is how a replacement trust anchor is attached.

acme2certifier can rewrite the PEM bundle **after** the CA handler returns it, before the certificate is stored. This is handler-independent (enroll, poll, and trigger). It is off by default; the bundle is not parsed when both options are unset.

This does **not** replace OpenSSL/XCA `ca_cert_chain_list`, which is how those handlers *build* a chain when the CA does not return one.

The first certificate in the bundle is the end-entity certificate (RFC 8555 `MUST`) and is never dropped or replaced.

## `cert_chain_skip_list`

Optional JSON list of SHA-256 fingerprints. Any certificate in the handler bundle that matches is dropped.

Use this for a **suffix** of the chain (the self-signed root, or the issuing CA plus that root). After skip, remaining certificates must still certify the previous one (RFC 8555) unless `cert_chain_link_check` is `False`. Skipping a middle certificate while keeping what followed it (for example dropping the ICA and keeping the root) is a configuration error.

- Matching uses the fingerprint, not the subject name, so re-issuing an intermediate under the same DN does not quietly change what gets filtered.
- Fingerprints are normalized (lowercase hex, colons and spaces ignored).
- Listing the end-entity certificate is a configuration error.

```config
[CAhandler]
...
cert_chain_skip_list: ["eb3178e37d34b4981108a757dd3cb42c3989dc06ad87507bb16f75973342910f"]
```

Fingerprints:

```bash
openssl x509 -in root-ca.pem -noout -fingerprint -sha256 | cut -d= -f2 | tr -d ':' | tr 'A-Z' 'a-z'
```

Typical use: drop the self-signed root the CA always includes.

## `cert_chain_append`

Optional JSON list of PEM files appended after skip. Each file may contain one certificate or a chain. Relative paths are resolved against `ACME2CERTIFIER_BASE_DIR` when that variable is set. Files are read when the CA handler is bound (restart after replacing a PEM).

Each appended certificate must certify the previous one (issuer name and signature) unless `cert_chain_link_check` is `False`. Appending the end-entity certificate, or a certificate already in the remaining chain, is a configuration error.

```config
[CAhandler]
...
cert_chain_skip_list: ["eb3178e37d34b4981108a757dd3cb42c3989dc06ad87507bb16f75973342910f"]
cert_chain_append: ["/var/www/acme2certifier/volume/cross-signed-ica.pem", "/var/www/acme2certifier/volume/new-root.pem"]
```

Typical use: omit the CA's self-signed root, then attach a cross-signed intermediate and the replacement trust anchor.

Local throwaway CAs used for CI. Bootstrap the openssl lab CA (not stored in git), then build append PEMs:

```bash
tools/make_test_cas.sh bootstrap   # writes test/ca root/sub key+cert+CRL
tools/make_test_cas.sh append      # writes test/new_ca new-root / cross PEMs
```

The append mode prints `cert_chain_skip_list` / `cert_chain_append` snippets. Defaults: source `test/ca`, output `test/new_ca`. Cross-signing the old root uses `openssl ca -ss_cert` (subject + SPKI from the cert).

## `cert_chain_append_matching_only`

Default `False` attempts to append all configured certificates, subject to `cert_chain_link_check`. Set to `True` to skip append candidates that do not certify the current last certificate (issuer name and signature). Candidates are processed individually in configured order, including certificates within a PEM file. Each accepted certificate becomes the last certificate for the next check. Skipped candidates are not retried; if none match, the chain is unchanged.

This permits a shared list of RSA and ECC cross-signed roots, after removing the original self-signed roots with `cert_chain_skip_list`:

```config
[CAhandler]
cert_chain_append: ["/var/www/acme2certifier/volume/rsa-cross.pem", "/var/www/acme2certifier/volume/ecc-cross.pem"]
cert_chain_append_matching_only: True
```

Filtering applies even when `cert_chain_link_check` is `False`. Unreadable or malformed certificates, end-entity certificates, and certificates already in the chain remain errors; leaf and duplicate checks run before filtering.

## `cert_chain_link_check`

Default `True`: a rewritten chain where a certificate does not certify the previous one fails enrollment. This applies after skip (remaining links) and after append (join and appended certs). Set to `False` to keep the bundle anyway (unlinked extra CA, or a skip that leaves a hole). A warning is logged for each broken link.

```config
[CAhandler]
...
cert_chain_skip_list: ["0685ac595a5ee17aec01b4529249385ec7228009e7b5e9fcd804c27af6c7f7c4"]
cert_chain_append: ["/var/www/acme2certifier/volume/other-root.pem"]
cert_chain_link_check: False
```

In [multi-handler](Multi-CAhandler-configuration) mode put these options on the named section (`[CAhandler:ejbca]`), not on the registry `[CAhandler]` block.

## EAB-profile overrides

When [EAB profiling](Enrollment-profiling-via-external-account-binding) is enabled, a kid profile may set `cert_chain_skip_list`, `cert_chain_append`, `cert_chain_append_matching_only`, and `cert_chain_link_check` in the `cahandler` block. Keys present in the profile replace the bound `acme_srv.cfg` values for that account (including an empty list). Omitted keys keep the bound values.

These keys are not setattr'd onto the CA handler. Skip-list fingerprints are parsed the same way as config; append paths are read when the profile is applied. `eab_profiling` must be on. Invalid overlay fails enrollment (fail closed).
