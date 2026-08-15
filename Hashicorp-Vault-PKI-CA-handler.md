<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- Hashicorp Vault PKI CA-handler -->

# Hashicorp Vault PKI CA-handler

<table align="right"><tr><td valign="top"><p><strong>Navigation</strong></p><ul><li><a href="Home">Home</a></li><li><strong>Other</strong><ul><li><a href="ACME-CA-handler">ACME CA handler</a></li><li><a href="Asynchronous-Mode-async_mode-in-acme2certifier">Asynchronous Mode (`async_mode`) in acme2certifier</a></li><li><a href="CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System">CA Handler for an OpenSSL-based CA Stored on Local File System</a></li><li><a href="CA-handler-for-Digicert-CertCentral">CA handler for Digicert CertCentral</a></li><li><a href="CA-handler-for-EJBCA">CA handler for EJBCA</a></li><li><a href="CA-handler-for-Entrust-ECS-Enterprise">CA handler for Entrust ECS Enterprise</a></li><li><a href="CA-handler-for-Insta">CA handler for Insta</a></li><li><a href="CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service">CA Handler for Microsoft Certification Authority Web Enrollment Service</a></li><li><a href="CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE">CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)</a></li><li><a href="CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager">CA Handler for NetGuard Certificate Lifecycle Manager</a></li><li><a href="CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier">CA handler for NetGuard Certificate Manager and Insta Certifier</a></li><li><a href="CA-Handler-for-OpenXPKI">CA Handler for OpenXPKI</a></li><li><a href="CA-Handler-for-XCA">CA Handler for XCA</a></li><li><a href="CA-handler-using-CMPv2-protocol">CA handler using CMPv2 protocol</a></li><li><a href="CA-handler-using-EST-protocol">CA handler using EST protocol</a></li><li><a href="CA-Polling-to-Check-Pending-Enrollment-Requests">CA Polling to Check Pending Enrollment Requests</a></li><li><a href="CA-Trigger">CA Trigger</a></li><li><a href="Configuration-options-for-acme2certifier">Configuration options for acme2certifier</a></li><li><a href="Containerized-installation">Containerized installation</a></li><li><a href="Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django">Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django</a></li><li><a href="DEB-Installation-on-Ubuntu-22.04">DEB Installation on Ubuntu 22.04</a></li><li><a href="Enrollment-of-End-User-Certificates-according-to-RFC8823">Enrollment of End-User Certificates according to RFC8823</a></li><li><a href="Enrollment-profiling-via-external-account-binding">Enrollment profiling via external account binding</a></li><li><a href="Example-commands-for-acme-clients">Example commands for acme clients</a></li><li><a href="External-Account-Binding">External Account Binding</a></li><li><a href="Hashicorp-Vault-PKI-CA-handler">Hashicorp Vault PKI CA-handler</a></li><li><a href="Hooks">Hooks</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9">How to build an acme2certifier cluster on Alma Linux 9</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Ubuntu-22.04">How to build an acme2certifier cluster on Ubuntu 22.04</a></li><li><a href="How-to-contribute-to-this-project">How to contribute to this project</a></li><li><a href="How-to-Create-Your-Own-CA-Handler">How to Create Your Own CA Handler</a></li><li><a href="Installation-on-Apache2-Running-on-Ubuntu-22.04">Installation on Apache2 Running on Ubuntu 22.04</a></li><li><a href="Installation-on-NGINX-Running-on-Alma-Linux-9">Installation on NGINX Running on Alma Linux 9</a></li><li><a href="Installation-on-Nginx-Running-on-Ubuntu-22.04">Installation on Nginx Running on Ubuntu 22.04</a></li><li><a href="Pass-Information-from-ACME-Client-to-CA-Handler">Pass Information from ACME Client to CA Handler</a></li><li><a href="Prevalidated-Domain-List-Feature-for-ACME-Authorization">Prevalidated Domain List Feature for ACME Authorization</a></li><li><a href="Proxy-Support-in-acme2certifier">Proxy Support in acme2certifier</a></li><li><a href="Reporting-and-Housekeeping">Reporting and Housekeeping</a></li><li><a href="RPM-Installation-on-AlmaLinux-9">RPM Installation on AlmaLinux 9</a></li><li><a href="SOAP-CA-Handler-Prototype">SOAP CA Handler Prototype</a></li><li><a href="Support-for-ACME-profiling">Support for ACME profiling</a></li><li><a href="Support-for-External-Databases">Support for External Databases</a></li><li><a href="Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges">Support for TNAuthList Identifier and tkauth-01 Challenges</a></li><li><a href="Upgrading-acme2certifier">Upgrading acme2certifier</a></li><li><a href="Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments">Using cert manager to enroll certificate in Kubernetes environments</a></li></ul></li></ul></td></tr></table>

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

acme2certifier supports the the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling) allowing an acme-client to specify a `vault-role` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"vault-role1": "http://foo.bar/vault-role1", "vault-role2": "http://foo.bar/vault-role2", "vault-role3": "http://foo.bar/vault-role3"}
```

Once enabled, a client can specify the cert_profile_name to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http run --profile vault-role1
```

## eab profiling

This handler can use the [eab profiling feature](Enrollment-profiling-via-external-account-binding) to allow individual enrollment configuration per acme-account as well as restriction of CN and SANs to be submitted within the CSR. The feature is disabled by default and must be activatedd in `acme_srv.cfg`

```cfg
[EABhandler]
eab_handler_file: examples/eab_handler/kid_profile_handler.py
key_file: <profile_file>
eab_profiling: True

[CAhandler]
...
```

Below is an example key file used during regression testing:

- ACME clients using `keyid_00` can submit vault-role parameters "clientauth" or "serverauth" as part of an enrollmnet request (see above section)
- ACME clients using `keyid_01` enroll certificates from a different CA (pki-path `pki_alternate`) with the vault-role `vault-alternate`
- ACME clients using `keyid_03` are using a specific list of allowed domains
- ACME clients using `keyid_04` are using the paramters configured in `acme_srv_cfg`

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
