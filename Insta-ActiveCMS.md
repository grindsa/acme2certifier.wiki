<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Insta ActiveCMS -->
<!-- wiki-category: CA Handlers -->

# Connecting to Insta ActiveCMS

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

## Prerequisites

- ActiveCMS needs to have the Active Security API activated.
- You need to have a user, password, and an API key to access the ASA.
- You need to have permissions to revoke and enroll certificates.

## Configuration

Modify the server configuration (`/acme_srv/acme_srv.cfg`) and add the following parameters:

```config
[CAhandler]
handler_module: acme2certifier.cahandlers.asa_ca_handler
api_host: http://<ip>:<port>
api_user: <user>
api_password: <password>
api_key: <api_key>
ca_bundle: <value>
ca_name: <ca_name>
profile_name: <value>
cert_validity_days: <days>
request_timeout: 30
request_retries: 3
```

### Parameter Descriptions

- `api_host` - URL of the Active Security API.
- `api_user` - REST user.
- `api_user_variable` - *Optional* - Name of the environment variable containing the REST username (a configured `api_user` parameter in `acme_srv.cfg` takes precedence).
- `api_password` - Password for the REST user.
- `api_password_variable` - *Optional* - Name of the environment variable containing the password for the REST user (a configured `api_password` parameter in `acme_srv.cfg` takes precedence).
- `api_key` - Key for the REST user.
- `api_key_variable` - *Optional* - Name of the environment variable containing the API key for REST access (a configured `api_key` parameter in `acme_srv.cfg` takes precedence).
- `ca_bundle` - Certificate bundle needed to validate the server certificate. Can be `True`/`False` or a filename (default: `None`).
- `ca_name` - Name of the CA used to enroll certificates.
- `profile_name` - Profile name.
- `cert_validity_days` - *Optional* - Certificate validity in days (default: `30`).
- `request_timeout` - *Optional* - Per-request HTTP timeout in seconds (default: `10`).
- `request_retries` - *Optional* - Number of attempts for ASA API calls on transport errors (default: `3`).
- `enrollment_config_log` - *Optional* - Log enrollment parameters (default: `False`).
- `enrollment_config_log_skip_list` - *Optional* - List of enrollment parameters not to be logged, in JSON format. Example: `["parameter1", "parameter2"]` (default: `[]`).
- `allowed_domainlist` - *Optional* - List of domain names allowed for enrollment, in JSON format. Example: `["bar.local$", "bar.foo.local"]` (default: `[]`).

### Increase Enrollment Timeout

It is recommended to increase the enrollment timeout to prevent `acme2certifier` from closing the connection too early. Size it to cover multiple ASA round-trips (`request_timeout × request_retries × ~4` API calls).

```config
[Certificate]
enrollment_timeout: 120
```

### Retrieving CA and Profile Information

You can retrieve the list of certificate authorities by running the following REST call against ASA:

```bash
root@rlh:~# curl -u "$api_user":"$api_password" -H "x-api-key: <api_key>" $api_host'/list_issuers'
```

You can retrieve the list of profiles by running the following REST call against ASA (the `ca_name` parameter must be [URL-encoded](https://en.wikipedia.org/wiki/Percent-encoding)):

```bash
root@rlh:~# curl -u "$api_user":"$api_password" -H "x-api-key: <api_key>" $api_host'/list_profiles?issuerName=<ca_name>'
```

The CA handler will verify the `ca_name` and `profile_name` parameters before enrollment.

## Passing a Profile ID from Client to Server

acme2certifier supports the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling), allowing an acme-client to specify a `profile_name` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"profile1": "http://foo.bar/profile1", "profile2": "http://foo.bar/profile2", "profile3": "http://foo.bar/profile3"}
```

Once enabled, a client can specify the profile_name to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego run --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http --profile profile2
```

Further, this handler makes use of the [header_info_list feature](Pass-Information-from-ACME-Client-to-CA-Handler), allowing an ACME client to specify a `profile_name` to be used during certificate enrollment. This feature is disabled by default and must be activated in `acme_srv.cfg` as shown below:

```config
[Order]
...
header_info_list: ["HTTP_USER_AGENT"]
```

The ACME client can then specify the `profile_name` as part of its user-agent string.

### Example for acme.sh

```bash
docker exec -i acme-sh acme.sh --server http://<acme-srv> --issue -d <fqdn> --standalone --useragent profile_name=<profile-name> --debug 3 --output-insecure
```

### Example for Lego

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego run --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" --user-agent profile_name=<profile_name> -d <fqdn> --http
```
