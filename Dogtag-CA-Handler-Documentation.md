<!-- markdownlint-disable  MD013 -->

<!-- wiki-title: Dogtag CA Handler Documentation -->
<!-- wiki-category: CA Handlers -->

# [Dogtag CA](https://www.dogtagpki.org/) Handler Documentation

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

## Prerequisites

Before using the `dogtag_ca_handler`, ensure the following prerequisites are met:

- _Dogtag CA Server_: [A Dogtag Certificate Authority (CA) server](https://www.dogtagpki.org/) must be installed, configured, and running. The handler communicates with the Dogtag CA via its REST API endpoints.
- _User Account_: An administrative user account must exist on the Dogtag CA with sufficient privileges to enroll, approve, and manage certificates.
- _Network Access_: The system running the handler must have network access to the Dogtag CA server (typically on port 8443 for HTTPS).

## Limitations

- By default Dogtag CA requires that all certificate signing requests (CSRs) include a Common Name (CN) in the subject. CSRs without a CN will be rejected. There is an [option to create a profile copying the first SAN to CN](../.github/actions/wf_specific/dogtag_ca_handler/dogtag_prep/action.yml#L126) if an CSR without CN gets submitted.
- Only profiles enabled and configured on the Dogtag CA can be used for enrollment. Ensure the required profiles are available and enabled.
- The handler supports workflows where certificate requests may require approval. Ensure your Dogtag CA is configured accordingly.

## Creating a API-User and API-User Key

To interact with the Dogtag CA, you need a user and a corresponding key/certificate. The following commands demonstrate how to create a user and generate the necessary key and certificate directly on the Dogtag CA host:

Before running the commands below, define the following variables in your shell:

```sh
# Define user and password variables
ADMIN_USER="PKI Administrator for acme"
A2C_USER="api-user"
ADMIN_PASSWORD="<ADMIN_PASSWORD>"   # Replace with the actual admin password
A2C_PASSWORD="<A2C_PASSWORD>"       # Replace with the actual API user password
```

```sh
# Add a user to Dogtag CA
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-user-add "$A2C_USER" --fullName 'REST API Service Account' <<< 'y'

# Set the user's password
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-user-mod "$A2C_USER" --password "$A2C_PASSWORD"

# Enable the required profile
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-profile-enable caDirUserCert

# Generate a private key for the user
openssl genrsa -out "$A2C_USER.key" 2048

# Create a certificate signing request (CSR)
openssl req -new -key "$A2C_USER.key" -out "$A2C_USER.csr" -subj "/CN=$A2C_USER"

# Submit the CSR to Dogtag CA
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-cert-request-submit --profile caServerCert --csr-file "$A2C_USER.csr" > req_response.txt

# Approve the certificate request
# (Extracts the request ID and approves it)
REQ_ID=$(grep 'Request ID' req_response.txt | awk '{print $3}')
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-cert-request-review "$REQ_ID" --action approve > cert_response.txt

# Export the issued certificate
# (Extracts the certificate ID and exports it)
CERT_ID=$(grep 'Certificate ID' cert_response.txt | awk '{print $3}')
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-cert-export "$CERT_ID" --output-file "$A2C_USER.crt"

# Add the certificate to the user
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-user-cert-add "$A2C_USER" --input "$A2C_USER.crt"

# Verify the user certificate
pki -c "$ADMIN_PASSWORD" -n "$ADMIN_USER" ca-user-cert-find "$A2C_USER"
```

## Configuration Parameters

The `dogtag_ca_handler` is configured via a configuration file (e.g., `acme_srv.cfg`). Below are the main parameters and their descriptions:

| Parameter                | Description                                                                                 |
|--------------------------|---------------------------------------------------------------------------------------------|
| `handler_module`         | Dotted module path (preferred), e.g. `acme2certifier.cahandlers.dogtag_ca_handler`.        |
| `handler_file`           | **Deprecated.** Path to the handler Python file. Prefer `handler_module`.                   |
| `api_host`               | Base URL of the Dogtag CA REST API (e.g., `https://dogtag.acme:8443`).                     |
| `client_key`             | Path to the user's private key file.                                                        |
| `client_cert`            | Path to the user's certificate file.                                                        |
| `ca_bundle`              | Path to the CA bundle file or `False` to disable CA validation.                            |
| `profile`                | Name of the Dogtag CA profile to use for enrollment (e.g., `caServerCert`).                |
| `certrequest_approve`    | Set to `True` if certificate requests require approval.                                     |
| `enrollment_config_log`  | Set to `True` to enable logging of enrollment configuration.                                |
| `allowed_domainlist`     | List of allowed domains for certificate issuance (e.g., `["*.foo.bar", "*.acme"]`).      |
| `request_timeout`        | Timeout in seconds for API requests (default: 30).                                         |
| `proxy`                  | Proxy URL if requests should be routed through a proxy.                                     |
| `eab_handler`            | Path to the EAB handler file if using External Account Binding.                             |
| `eab_profiling`          | Set to `True` to enable EAB profiling.                                                      |
| `enrollment_config_log_skip_list` | List of config log entries to skip.                                                  |

### Example Configuration

```yaml
handler_module: acme2certifier.cahandlers.dogtag_ca_handler
api_host: https://dogtag.acme:8443
client_key: volume/acme/a2c.key
client_cert: volume/acme/a2c.crt
ca_bundle: False
profile: caServerCert
certrequest_approve: True
enrollment_config_log: True
allowed_domainlist: ["*.foo.bar", "*.acme"]
request_timeout: 30
proxy: ""
header_info_field: False
eab_handler: ""
eab_profiling: False
enrollment_config_log_skip_list: []
profiles: {"caServerCert": "http://foo.bar/caservercert", "Webserver": "http://foo.bar/webserver"}
```

## Passing a profile from client to server

acme2certifier supports the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling), allowing an acme-client to specify a `profile` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"Webserver": "http://foo.bar/webserver", "Shorliving": "http://foo.bar/shortliving", "caServerCert": "http://foo.bar/caservercert"}
```

Once enabled, a client can specify the profile_id to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http run --profile Webserver
```

## EAB profiling

This handler can use the [eab profiling feature](Enrollment-profiling-via-external-account-binding) to allow individual enrollment configuration per acme-account as well as restriction of CN and SANs to be submitted within the CSR. The feature is disabled by default and must be activatedd in `acme_srv.cfg`

```cfg
[EABhandler]
eab_handler_module: acme2certifier.eabhandlers.kid_profile_handler
key_file: <profile_file>
eab_profiling: True

[CAhandler]
...
```

Below is an example key-file used during regression testing:

```json
{
  "keyid_00": {
    "hmac": "V2VfbmVlZF9hbm90aGVyX3ZlcnkfX2xvbmdfaG1hY190b19jaGVja19lYWJfZm9yX2tleWlkXzAwX2FzX2xlZ29fZW5mb3JjZXNfYW5faG1hY19sb25nZXJfdGhhbl8yNTZfYml0cw",
    "cahandler": {
      "profile": ["Webserver", "caServerCert", "p102"],
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"]
    }
  },
  "keyid_01": {
    "hmac": "YW5vdXRoZXJfdmVyeV9sb25nX2htYWNfZm9yX2tleWlkXzAxX3doaWNoIHdpbGxfYmUgdXNlZF9kdXJpbmcgcmVncmVzc2lvbg",
    "cahandler": {
      "profile": "caServerCert",
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"],
      "ca_name": "subca2"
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

## Additional Notes

- Ensure all file paths in the configuration are accessible to the handler process.
- For production deployments, secure all credentials and sensitive files.
- Consult the Dogtag CA documentation for advanced configuration and troubleshooting.
