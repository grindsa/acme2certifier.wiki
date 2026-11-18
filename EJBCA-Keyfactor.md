<!-- markdownlint-disable  MD013 -->

<!-- wiki-title: EJBCA / Keyfactor -->
<!-- wiki-category: CA Handlers -->

# Connecting to Keyfactor's EJBCA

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

This handler can be used to enroll certificates from the [Open Source version of Keyfactor's EJBCA](https://www.ejbca.org) as ACME support is only available in the Enterprise version.

## Prerequisites

- [EJBCA](https://www.ejbca.org) needs to have the RESTv1-service enabled
- you'll need:
  - a [client certificate and key in p12](https://docs.keyfactor.com/ejbca/latest/authentication-methods) format to authenticate towards the REST service
  - the name of the CA issuing the certificates from EJBA admin UI
  - an enrolment code, and a username (optional when `username_append_cn` is used)
  - a [certificate profile name](https://docs.keyfactor.com/ejbca/latest/certificate-profiles-overview)
  - an [end-entity profile name](https://docs.keyfactor.com/ejbca/latest/end-entity-profiles-overview)

The handler requires the installation of the python [requests_pkcs12](https://github.com/m-click/requests_pkcs12) module. The module can be installed via [pypi](https://pypi.org/project/requests-pkcs12/), RPMs for RH8 can be found in my [rpm-repo](https://github.com/grindsa/sbom/tree/main/rpm-repo/RPMs)

## Configuration

- modify the server configuration (`acme_srv.cfg`) and add the following parameters

```config
[CAhandler]
handler_module: acme2certifier.cahandlers.ejbca_ca_handler
api_host: https://<fqdn or ip>:8443
cert_file: <filename>
cert_passphrase: <passphrase>
ca_bundle: <filename>
cert_profile_name: <name>
ee_profile_name: <name>
username: <name>
username_append_cn: <True|False>
enrollment_code: <value>
ca_name: <name>
request_timeout: <seconds>
```

- api_host - URL of the EJBCA-Rest service
- cert_file - certificate and key in pkcs#12 format to authenticate towards EJBCA-Rest service
- cert_passphrase - passphrase to access the pkcs#12 container
- cert_passphrase_variable - *optional* - name of the environment variable containing the cert_passphrase (a configured `cert_passphrase` parameter in acme_srv.cfg takes precedence)
- ca_bundle - optional - ca certificate chain in pem format needed to validate the EJBCA server certificate - can be True/False or a filename (default: True)
- username - EJBCA username. *optional* when `username_append_cn` is set, in which case the common-name is used on its own
- username_variable - *optional* - name of the environment variable containing the EJBCA username (a configured `username` parameter in acme_srv.cfg takes precedence)
- username_append_cn - *optional* - add common-name (or 1st SAN) to EJBCA username to allow a better differentiation in the EJBCA-UI. Leaving `username` unset then names the end-entity after the common-name alone
- enrollment_code - enrollment code
- enrollment_code_variable - *optional* - name of the environment variable containing the enrollment_code for the EJBCA user (a configured `enrollment_code` parameter in acme_srv.cfg takes precedence)
- cert_profile_name - name of the certificate profile
- ee_profile_name - name of the end entity profile
- ca_name - name of the CA used to enroll certificates
- cert_chain_skip_list - optional - handler-independent JSON list of SHA-256 fingerprints to drop from the chain returned by EJBCA (typically the self-signed root). See [Rewriting the certificate chain](Certificate-chain-rewrite)
- cert_chain_append - optional - handler-independent JSON list of PEM files appended after skip (typically a cross-signed intermediate and replacement root). See [Rewriting the certificate chain](Certificate-chain-rewrite)
- allowed_domainlist - optional - list of domain-names allowed for enrollment in JSON format, for example: \["bar.local$, bar.foo.local\] (default: \[\])
- enrollment_config_log - optional - log enrollment parameters (default False)
- enrollment_config_log_skip_list - optional - list of enrollment parameters not to be logged in JSON format, for example: \[ "parameter1", "parameter2" \] (default: \[\])
- request_timeout - optional - requests timeout in seconds for requests (default: 5s)

You can test the connection by running the following curl command against your EJBCA server.

```bash
root@rlh:~#  curl https://<api-host>/ejbca/ejbca-rest-api/v1/certificate/status --cert-type P12 --cert <cert_file>:<cert_passphrase> --cacert <ca_bundle>
```

The response to this call will show a dictionary containing status und version number of the server.

```json
{
  "status":"OK",
  "version":"1.0",
  "revision":"EJBCA 7.11.0 Community (8d14e27cda0b32eba35a1fd1423f8e6a31d1ed8e)"
}
```

Use your favorite acme client for certificate enrollment. A list of clients used in our regression can be found in the [disclaimer section of our README file](Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django)

## Passing a profile_id from client to server

acme2certifier supports the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling), allowing an acme-client to specify a `cert_profile_name` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"profile1": "http://foo.bar/profile1", "profile2": "http://foo.bar/profile2", "profile3": "http://foo.bar/profile3"}
```

Once enabled, a client can specify the cert_profile_name to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego run --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http --profile profile2
```

Further, this handler makes use of the [header_info_list feature](Pass-Information-from-ACME-Client-to-CA-Handler) allowing an ACME client to specify a certificate profile to be used during certificate enrollment. This feature is disabled by default and must be activated in `acme_srv.cfg` as shown below

```config
[Order]
...
header_info_list: ["HTTP_USER_AGENT"]
```

The ACME client can then specify the profileID as part of its user-agent string.

Example for acme.sh:

```bash
docker exec -i acme-sh acme.sh --server http://<acme-srv> --issue -d <fqdn> --standalone --useragent cert_profile_name=acme_clt --debug 3 --output-insecure
```

Example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego run --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" --user-agent cert_profile_name=acme_clt -d <fqdn> --http
```

## eab profiling

This handler can use the [eab profiling feature](Enrollment-profiling-via-external-account-binding) to allow individual enrollment configuration per acme-account as well as restriction of CN and SANs to be submitted within the CSR. The feature is disabled by default and must be activatedd in `acme_srv.cfg`

```cfg
[EABhandler]
eab_handler_module: acme2certifier.eabhandlers.kid_profile_handler
key_file: <profile_file>
eab_profiling: True

[CAhandler]
...
```

Below is an example key file used during regression testing:

```json
{
  "keyid_00": {
    "hmac": "V2VfbmVlZF9hbm90aGVyX3ZlcnkfX2xvbmdfaG1hY190b19jaGVja19lYWJfZm9yX2tleWlkXzAwX2FzX2xlZ29fZW5mb3JjZXNfYW5faG1hY19sb25nZXJfdGhhbl8yNTZfYml0cw",
    "cahandler": {
      "cert_profile_name": ["acmeca2", "acmeca1"],
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"]
    }
  },
  "keyid_01": {
    "hmac": "YW5vdXRoZXJfdmVyeV9sb25nX2htYWNfZm9yX2tleWlkXzAxX3doaWNoIHdpbGxfYmUgdXNlZF9kdXJpbmcgcmVncmVzc2lvbg",
    "cahandler": {
      "cert_profile_name": "acmeca2",
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.acme"],
      "ca_name": "acmeca"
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
