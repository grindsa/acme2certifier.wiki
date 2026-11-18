<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Prevalidated Domain/IP/Email List Features for ACME Authorization -->
<!-- wiki-category: Features -->

# Prevalidated Domain, IP, and Email List Features for ACME Authorization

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

The ACME Authorization module supports three prevalidation features:

- `prevalidated_domainlist`: List of DNS domains considered pre-authorized for certificate issuance.
- `prevalidated_iplist`: List of IP addresses or CIDR ranges considered pre-authorized for certificate issuance.
- `prevalidated_emaillist`: List of email addresses considered pre-authorized for certificate issuance (for S/MIME or email identifier ACME flows).

When enabled, any ACME authorization request for a matching domain, IP, or email will be automatically marked as valid, bypassing the standard ACME challenge validation process.

**These features introduce significant security risks if misused.**

### Full-universe wildcards

The following entries in `[Authorization]` disable DCV for *all* identifiers of that type and are ignored unless `ACME2CERTIFIER_I_KNOW_THE_RISK=1` is set (testing only); acknowledgement is logged at `CRITICAL`. How to set the env: [Security break-glass gate](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK).

- `prevalidated_domainlist = ["*"]` (sole entry; spaces around `*` are ignored)
- `prevalidated_iplist` entries with prefix length 0 (`0.0.0.0/0`, `::/0`)

Scoped patterns such as `*.example.com` or `10.0.0.0/8` are **not** gated.

**EAB profiling:** The same unbounded entries in an account's `authorization` profile section are **not** break-glass-gated. EAB profiling is an operator-controlled feature; profile-store integrity and careful review of kid profiles are the control. Applying EAB `["*"]` or `/0` IP networks is logged at `WARNING`. Do not set `ACME2CERTIFIER_I_KNOW_THE_RISK` solely to enable these via EAB — that env also unlocks unrelated security disables.

## How It Works

- When a new authorization request is processed, the Authorization class checks if the requested identifier matches any entry in the corresponding prevalidated list.
  - For DNS identifiers, `prevalidated_domainlist` is checked.
  - For IP identifiers, `prevalidated_iplist` is checked.
  - For email identifiers, `prevalidated_emaillist` is checked.
- If a match is found, the authorization status is set to `valid` immediately, and the associated order gets marked as `ready` (if order info is available).
- ACME Clients following RFC8555 will then skip the challenge validation process and directly finalize the order by submitting a CSR.

The feature can be enabled in two ways:

- **Direct Configuration:** By setting the relevant option in the `acme_srv.cfg` configuration file.
- **ACME Profiling (EAB Profile):** By enabling EAB profiling, which can dynamically provide prevalidated lists for specific accounts via the EAB handler/profile mechanism.

## Enabling the Features

### 1. Direct Configuration in `acme_srv.cfg`

Add the following to your `[Authorization]` section as needed:

```ini
[Authorization]
prevalidated_domainlist = ["example.com", "trusted.example.org"]
prevalidated_iplist = ["192.168.1.0/24", "10.0.0.1"]
prevalidated_emaillist = ["admin@example.com", "user@trusted.org"]
```

- Each value must be a valid JSON array (domains, IPs/CIDRs, or email addresses).
- Restart the ACME service after changing the configuration.

### 2. Enabling via ACME Profiling (EAB Profile)

If you use EAB (External Account Binding) profiles, you can provide any of the prevalidated lists for specific accounts. This is controlled by the `eab_profiling` and `eab_handler` options, and the profile data structure must include the relevant lists:

Example EAB profile snippet:

```json
{
  "keyid_03": {
    "authorization": {
      "prevalidated_domainlist": ["profiled.example.com"],
      "prevalidated_iplist": ["10.10.0.0/16", "203.0.113.5"],
      "prevalidated_emaillist": ["profiled@example.com"]
    }
  }
}
```

When an account with key ID `keyid_03` requests authorization, the specified domains, IPs, or emails will be approved for that account.

## Security Implications

**Warning: Enabling any prevalidated list feature can severely weaken the security of your ACME deployment.**

- Any identifier listed in a prevalidated list will be issued certificates without proof of control.
- If the lists are set globally, any client can obtain certificates for those identifiers.
- Use these features only in tightly controlled environments, such as internal PKIs or for legacy migration scenarios.
- Always audit and restrict the lists to the minimum set of identifiers required.
- Consider using EAB profiling to scope prevalidation to specific accounts rather than globally.
- Treat EAB `["*"]` / `/0` as intentional full-account DCV bypass; protect the profile store and review kid profiles carefully. Unbounded EAB apply is logged at WARNING.

## Example Configuration

**acme_srv.cfg:**

```ini
[Authorization]
prevalidated_domainlist = ["internal.example.com", "vpn.example.com"]
prevalidated_iplist = ["10.0.0.0/8", "203.0.113.5"]
prevalidated_emaillist = ["admin@internal.example.com", "alerts@vpn.example.com"]
```

**EAB Profile JSON:**

```json
{
  "special_kid": {
    "authorization": {
      "prevalidated_domainlist": ["special.example.com"],
      "prevalidated_iplist": ["172.16.0.0/12"],
      "prevalidated_emaillist": ["special@special.example.com"]
    }
  }
}
```

## References

- See the `Authorization` class in `acme_srv/authorization.py` for implementation details.
- For EAB profiling, refer to your EAB handler and profile documentation.

______________________________________________________________________

**Again: Use with extreme caution.** These features are for advanced administrators who understand the security trade-offs.
