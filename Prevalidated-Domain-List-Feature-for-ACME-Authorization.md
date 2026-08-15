<!-- markdownlint-disable MD013 -->

<!-- wiki-title Prevalidated Domain List Feature for ACME Authorization -->

# Prevalidated Domain List Feature for ACME Authorization

<table align="right"><tr><td valign="top"><p><strong>Navigation</strong></p><ul><li><a href="Home">Home</a></li><li><strong>Other</strong><ul><li><a href="ACME-CA-handler">ACME CA handler</a></li><li><a href="Asynchronous-Mode-async_mode-in-acme2certifier">Asynchronous Mode (`async_mode`) in acme2certifier</a></li><li><a href="CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System">CA Handler for an OpenSSL-based CA Stored on Local File System</a></li><li><a href="CA-handler-for-Digicert-CertCentral">CA handler for Digicert CertCentral</a></li><li><a href="CA-handler-for-EJBCA">CA handler for EJBCA</a></li><li><a href="CA-handler-for-Entrust-ECS-Enterprise">CA handler for Entrust ECS Enterprise</a></li><li><a href="CA-handler-for-Insta">CA handler for Insta</a></li><li><a href="CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service">CA Handler for Microsoft Certification Authority Web Enrollment Service</a></li><li><a href="CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE">CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)</a></li><li><a href="CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager">CA Handler for NetGuard Certificate Lifecycle Manager</a></li><li><a href="CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier">CA handler for NetGuard Certificate Manager and Insta Certifier</a></li><li><a href="CA-Handler-for-OpenXPKI">CA Handler for OpenXPKI</a></li><li><a href="CA-Handler-for-XCA">CA Handler for XCA</a></li><li><a href="CA-handler-using-CMPv2-protocol">CA handler using CMPv2 protocol</a></li><li><a href="CA-handler-using-EST-protocol">CA handler using EST protocol</a></li><li><a href="CA-Polling-to-Check-Pending-Enrollment-Requests">CA Polling to Check Pending Enrollment Requests</a></li><li><a href="CA-Trigger">CA Trigger</a></li><li><a href="Configuration-options-for-acme2certifier">Configuration options for acme2certifier</a></li><li><a href="Containerized-installation">Containerized installation</a></li><li><a href="Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django">Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django</a></li><li><a href="DEB-Installation-on-Ubuntu-22.04">DEB Installation on Ubuntu 22.04</a></li><li><a href="Enrollment-of-End-User-Certificates-according-to-RFC8823">Enrollment of End-User Certificates according to RFC8823</a></li><li><a href="Enrollment-profiling-via-external-account-binding">Enrollment profiling via external account binding</a></li><li><a href="Example-commands-for-acme-clients">Example commands for acme clients</a></li><li><a href="External-Account-Binding">External Account Binding</a></li><li><a href="Hashicorp-Vault-PKI-CA-handler">Hashicorp Vault PKI CA-handler</a></li><li><a href="Hooks">Hooks</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9">How to build an acme2certifier cluster on Alma Linux 9</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Ubuntu-22.04">How to build an acme2certifier cluster on Ubuntu 22.04</a></li><li><a href="How-to-contribute-to-this-project">How to contribute to this project</a></li><li><a href="How-to-Create-Your-Own-CA-Handler">How to Create Your Own CA Handler</a></li><li><a href="Installation-on-Apache2-Running-on-Ubuntu-22.04">Installation on Apache2 Running on Ubuntu 22.04</a></li><li><a href="Installation-on-NGINX-Running-on-Alma-Linux-9">Installation on NGINX Running on Alma Linux 9</a></li><li><a href="Installation-on-Nginx-Running-on-Ubuntu-22.04">Installation on Nginx Running on Ubuntu 22.04</a></li><li><a href="Pass-Information-from-ACME-Client-to-CA-Handler">Pass Information from ACME Client to CA Handler</a></li><li><a href="Prevalidated-Domain-List-Feature-for-ACME-Authorization">Prevalidated Domain List Feature for ACME Authorization</a></li><li><a href="Proxy-Support-in-acme2certifier">Proxy Support in acme2certifier</a></li><li><a href="Reporting-and-Housekeeping">Reporting and Housekeeping</a></li><li><a href="RPM-Installation-on-AlmaLinux-9">RPM Installation on AlmaLinux 9</a></li><li><a href="SOAP-CA-Handler-Prototype">SOAP CA Handler Prototype</a></li><li><a href="Support-for-ACME-profiling">Support for ACME profiling</a></li><li><a href="Support-for-External-Databases">Support for External Databases</a></li><li><a href="Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges">Support for TNAuthList Identifier and tkauth-01 Challenges</a></li><li><a href="Upgrading-acme2certifier">Upgrading acme2certifier</a></li><li><a href="Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments">Using cert manager to enroll certificate in Kubernetes environments</a></li></ul></li></ul></td></tr></table>

## Overview

The `prevalidated_domainlist` feature in the ACME Authorization module allows a2c-administrators to specify a list of DNS domains that are considered pre-authorized (prevalidated) for certificate issuance. When enabled, any ACME authorization request for a domain in this list will be automatically marked as valid, bypassing the standard ACME challenge validation process.

This feature is intended for special use cases where certain domains are trusted by policy or infrastructure, and strict validation is not required. **It introduces significant security risks if misused.**

## How It Works

- When a new authorization request is processed, the Authorization class checks if the requested DNS identifier matches any entry in the `prevalidated_domainlist`.

- If a match is found, the authorization status is set to `valid` immediately, and the associated order gets marked as `ready`. ACME Clients following RFC8555 will then skip the challenge validation process and directly finalize the order by submitting a CSR.

- The feature can be enabled in two ways:

  - **Direct Configuration:** By setting the `prevalidated_domainlist` option in the `acme_srv.cfg` configuration file.

  - **ACME Profiling (EAB Profile):** By enabling EAB profiling, which can dynamically provide a `prevalidated_domainlist` for specific accounts via the EAB handler/profile mechanism.

## Enabling the Feature

### 1. Direct Configuration in `acme_srv.cfg`

Add the following to your `[Authorization]` section:

```ini
[Authorization]
prevalidated_domainlist: ["example.com", "trusted.example.org"]
```

- The value must be a valid JSON array of domain names.
- Restart the ACME service after changing the configuration.

### 2. Enabling via ACME Profiling (EAB Profile)

If you use EAB (External Account Binding) profiles, you can provide a `prevalidated_domainlist` for specific accounts. This is controlled by the `eab_profiling` and `eab_handler` options, and the profile data structure must include the domain list:

Example EAB profile snippet:

```json
{
  "keyid_03": {
    "authorization": {
      "prevalidated_domainlist": ["profiled.example.com"]
    }
  }
}
```

When an account with key ID `keyid_03` requests authorization, the specified domains will be approved for that account.

## Security Implications

**Warning: Enabling the prevalidated domain list feature can severely weaken the security of your ACME deployment.**

- Any domain listed in `prevalidated_domainlist` will be issued certificates without proof of control.
- If the list is set globally, any client can obtain certificates for those domains.
- Use this feature only in tightly controlled environments, such as internal PKIs or for legacy migration scenarios.
- Always audit and restrict the list to the minimum set of domains required.
- Consider using EAB profiling to scope prevalidation to specific accounts rather than globally.

## Example Configuration

**acme_srv.cfg:**

```ini
[Authorization]
prevalidated_domainlist = ["internal.example.com", "vpn.example.com"]
```

**EAB Profile JSON:**

```json
{
  "special_kid": {
    "authorization": {
      "prevalidated_domainlist": ["special.example.com"]
    }
  }
}
```

## References

- See the `Authorization` class in `acme_srv/authorization.py` for implementation details.
- For EAB profiling, refer to your EAB handler and profile documentation.

______________________________________________________________________

**Again: Use with extreme caution.** This feature is for advanced administrators who understand the security trade-offs.
