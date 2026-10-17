<!-- markdownlint-disable  MD013 -->

<!-- wiki-title: Enrollment of End-User Certificates according to RFC8823 -->
<!-- wiki-category: Features -->

# Enrollment of End-User Certificates according to RFC8823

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

## Introduction

This feature adds support for the enrollment of **End-User certificates** via the ACME protocol, following [RFC 8823: End-User Certificate Enrollment for the Automated Certificate Management Environment (ACME)](https://datatracker.ietf.org/doc/html/rfc8823).
RFC 8823 extends ACME to allow end-users (such as individuals requesting S/MIME certificates for email) to obtain certificates, not just server operators. This enables new use cases like secure email and client authentication.

## Prerequisites

### Server Side

- **ACME2Certifier** running version **0.39** or higher.
- **Email Server**: The ACME2Certifier instance must be able to send and receive emails for the challenge/response flow required by RFC 8823. This typically means configuring access to an SMTP and IMAP server.

### Client Side

- **ACME Client with RFC 8823 Support**: You need an ACME client that implements the RFC 8823 extension for end-user certificate enrollment. For testing, we used the [acme_email test client](https://github.com/polhenarejos/acme_email) by Pol Henarejos.

## How to Enable the Feature

**Configure Email Support in `acme_srv.cfg`**

Add or update the following section in your configuration file:

```cfg
[Default]
email_identifier_support = true
imap_server = imap.example.com
imap_port = 993
imap_use_ssl = true
smtp_server = smtp.example.com
smtp_port = 587
smtp_use_tls = true
username = acme2certifier
password = a2c-password
email = a2c@example.com
polling_timer = 60
connection_timeout = 30
...

[Order]
email_identifier_support: True
email_identifier_rewrite: True
```

Adjust the values to match your email server settings.

## Configuration Parameters

| Parameter                | Description                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------|
| `email_identifier_support` | Set to `true` to allow email identifiers for end-user certificates.                         |
| `email_identifier_rewrite` | Set to `true` to send email addresses as part of DNS identifiers. You need to enable this option when using the [acme_email test client](https://github.com/polhenarejos/acme_email), as the client is not fully RFC compliant. [Further details](https://github.com/polhenarejos/acme_email/issues/4) |
| `imap_server`            | IMAP server address for receiving challenge emails.                                          |
| `imap_port`              | IMAP server port (usually 993 for SSL).                                                      |
| `imap_use_ssl`           | Set to `true` to use SSL for IMAP connections.                                               |
| `smtp_server`            | SMTP server address for sending challenge emails.                                            |
| `smtp_port`              | SMTP server port (usually 587 for TLS).                                                      |
| `smtp_use_tls`           | Set to `true` to use TLS for SMTP connections.                                               |
| `username`               | acme2certifier username for authenticating to the email server.                              |
| `password`               | acme2certifier password for authenticating to the email server.                              |
| `email_address`          | email-address used by acme2certifier for sending and receiving emails.                       |
| `polling_timer`          | Interval (in seconds) for polling the mailbox for challenge responses.                       |
| `connection_timeout`     | Timeout (in seconds) for email server connections.                                           |

______________________________________________________________________

## Important Notes

- **Implementation Status:**
  The RFC 8823 feature is new and may be incomplete, as there are currently very few ACME clients supporting this extension.
  If you encounter issues or unexpected behavior, please [open an issue](https://github.com/grindsa/acme2certifier/issues) with details about your setup and the problem.

- **Client Compatibility:**
  For testing, we recommend the [acme_email test client](https://github.com/polhenarejos/acme_email). CLI parameters for certificate enrollment can be taken from the respective [github action](../.github/actions/wf_specific/emailreply_challengevalidation/acme_email_enroll/action.yml#L53)
  If you use another client, ensure it supports RFC 8823.

- **Feedback Encouraged:**
  Your feedback and bug reports are valuable to improve this feature and ensure interoperability with more clients.

**Reference:**

- [RFC 8823: End-User Certificate Enrollment for ACME](https://datatracker.ietf.org/doc/html/rfc8823)
- [ACME Email S/MIME Client](https://github.com/polhenarejos/acme_email)
