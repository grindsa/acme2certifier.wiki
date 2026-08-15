<!-- markdownlint-disable MD013 MD014 -->

<!-- wiki-title CA Handler for Microsoft Certification Authority Web Enrollment Service -->

# CA Handler for Microsoft Certification Authority Web Enrollment Service

<table align="right"><tr><td valign="top"><p><strong>Navigation</strong></p><ul><li><a href="Home">Home</a></li><li><strong>Other</strong><ul><li><a href="ACME-CA-handler">ACME CA handler</a></li><li><a href="Asynchronous-Mode-async_mode-in-acme2certifier">Asynchronous Mode (`async_mode`) in acme2certifier</a></li><li><a href="CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System">CA Handler for an OpenSSL-based CA Stored on Local File System</a></li><li><a href="CA-handler-for-Digicert-CertCentral">CA handler for Digicert CertCentral</a></li><li><a href="CA-handler-for-EJBCA">CA handler for EJBCA</a></li><li><a href="CA-handler-for-Entrust-ECS-Enterprise">CA handler for Entrust ECS Enterprise</a></li><li><a href="CA-handler-for-Insta">CA handler for Insta</a></li><li><a href="CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service">CA Handler for Microsoft Certification Authority Web Enrollment Service</a></li><li><a href="CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE">CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)</a></li><li><a href="CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager">CA Handler for NetGuard Certificate Lifecycle Manager</a></li><li><a href="CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier">CA handler for NetGuard Certificate Manager and Insta Certifier</a></li><li><a href="CA-Handler-for-OpenXPKI">CA Handler for OpenXPKI</a></li><li><a href="CA-Handler-for-XCA">CA Handler for XCA</a></li><li><a href="CA-handler-using-CMPv2-protocol">CA handler using CMPv2 protocol</a></li><li><a href="CA-handler-using-EST-protocol">CA handler using EST protocol</a></li><li><a href="CA-Polling-to-Check-Pending-Enrollment-Requests">CA Polling to Check Pending Enrollment Requests</a></li><li><a href="CA-Trigger">CA Trigger</a></li><li><a href="Configuration-options-for-acme2certifier">Configuration options for acme2certifier</a></li><li><a href="Containerized-installation">Containerized installation</a></li><li><a href="Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django">Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django</a></li><li><a href="DEB-Installation-on-Ubuntu-22.04">DEB Installation on Ubuntu 22.04</a></li><li><a href="Enrollment-of-End-User-Certificates-according-to-RFC8823">Enrollment of End-User Certificates according to RFC8823</a></li><li><a href="Enrollment-profiling-via-external-account-binding">Enrollment profiling via external account binding</a></li><li><a href="Example-commands-for-acme-clients">Example commands for acme clients</a></li><li><a href="External-Account-Binding">External Account Binding</a></li><li><a href="Hashicorp-Vault-PKI-CA-handler">Hashicorp Vault PKI CA-handler</a></li><li><a href="Hooks">Hooks</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9">How to build an acme2certifier cluster on Alma Linux 9</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Ubuntu-22.04">How to build an acme2certifier cluster on Ubuntu 22.04</a></li><li><a href="How-to-contribute-to-this-project">How to contribute to this project</a></li><li><a href="How-to-Create-Your-Own-CA-Handler">How to Create Your Own CA Handler</a></li><li><a href="Installation-on-Apache2-Running-on-Ubuntu-22.04">Installation on Apache2 Running on Ubuntu 22.04</a></li><li><a href="Installation-on-NGINX-Running-on-Alma-Linux-9">Installation on NGINX Running on Alma Linux 9</a></li><li><a href="Installation-on-Nginx-Running-on-Ubuntu-22.04">Installation on Nginx Running on Ubuntu 22.04</a></li><li><a href="Pass-Information-from-ACME-Client-to-CA-Handler">Pass Information from ACME Client to CA Handler</a></li><li><a href="Prevalidated-Domain-List-Feature-for-ACME-Authorization">Prevalidated Domain List Feature for ACME Authorization</a></li><li><a href="Proxy-Support-in-acme2certifier">Proxy Support in acme2certifier</a></li><li><a href="Reporting-and-Housekeeping">Reporting and Housekeeping</a></li><li><a href="RPM-Installation-on-AlmaLinux-9">RPM Installation on AlmaLinux 9</a></li><li><a href="SOAP-CA-Handler-Prototype">SOAP CA Handler Prototype</a></li><li><a href="Support-for-ACME-profiling">Support for ACME profiling</a></li><li><a href="Support-for-External-Databases">Support for External Databases</a></li><li><a href="Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges">Support for TNAuthList Identifier and tkauth-01 Challenges</a></li><li><a href="Upgrading-acme2certifier">Upgrading acme2certifier</a></li><li><a href="Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments">Using cert manager to enroll certificate in Kubernetes environments</a></li></ul></li></ul></td></tr></table>

This CA handler uses Microsoft's [Certification Authority Web Enrollment Service](<https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831649(v=ws.11)>) for certificate enrollment. It also utilizes a modified version of the Python library [magnuswatn](https://github.com/magnuswatn/)/[certsrv](https://github.com/magnuswatn/certsrv) to communicate with the enrollment service.

## Limitations

Be aware of the following limitations when using this handler:

- Authentication towards the Web Enrollment Service is limited to "basic," "NTLM," or "GSSAPI (Kerberos)." ClientAuth is not supported.
- Communication is limited to HTTPS.
- Revocation operations are not supported.

## Preparation

1. Microsoft Certification Authority Web Enrollment Service must be enabled and configured.
1. You need a set of credentials with permission to access the service and enrollment templates.
1. The authentication method (basic or NTLM) must be configured correctly.
1. *(Optional)*: If installing from RPM and using NTLM authentication, you need two additional Python modules: [python3-requests-ntlm](https://pypi.org/project/requests_ntlm/) and [python3-ntlm-auth](https://pypi.org/project/ntlm-auth/). These are not part of the standard or EPEL repositories. You can find them in the [A2C GitHub repository](https://github.com/grindsa/sbom/tree/main/rpm-repo/RPMs).
1. *(Optional)*: If installing from RPM and using GSSAPI authentication, you need two additional Python modules: [python3-requests-gssapi](https://pypi.org/project/requests-gssapi/) and [gssapi](https://pypi.org/project/gssapi/). These are also available in the [A2C GitHub repository](https://github.com/grindsa/sbom/tree/main/rpm-repo/RPMs).

### Verifying Service Access

Before configuring **acme2certifier**, verify access to the Web Enrollment Service:

- **NTLM authentication**:

```bash
curl -I --ntlm --user <user>:<password> -k https://<host>/certsrv/
```

- **Basic authentication**:

```bash
curl -I --user <user>:<password> -k https://<host>/certsrv/
```

- **GSSAPI authentication**:

```bash
export KRB5_CONFIG=<path>/krb5.conf
kinit <username>
curl --negotiate -u: <user>:<password> -k https://<host>/certsrv/
```

If the service is accessible, the response should return status code **200**:

```bash
HTTP/1.1 200 OK
Cache-Control: private
Content-Length: 3686
Content-Type: text/html
Server: Microsoft-IIS/10.0
Set-Cookie: - removed - ; secure; path=/
X-Powered-By: ASP.NET
```

### Extended Protection for Authentication (EPA) Configuration

When using GSSAPI (Kerberos) authentication, you may encounter issues if the Microsoft Certificate Services Web Enrollment Service has Extended Protection for Authentication (EPA) set to "Required". The current `requests-gssapi` library does not support EPA in "Required" mode, and the [developers are working on implementing this feature](https://github.com/pythongssapi/requests-gssapi/pull/57).

**Solution**: Change the EPA setting from "Required" to "Accept" in the IIS configuration for the Certificate Services Web Enrollment Service.

To modify the EPA setting:

1. Open **Internet Information Services (IIS) Manager** on the server hosting the Certificate Services Web Enrollment Service
1. Navigate to the **Default Web Site** → **CertSrv** application
1. Double-click on **Authentication** in the Features View
1. Select **Windows Authentication** and click **Advanced Settings**
1. In the **Extended Protection** dropdown, change from **Required** to **Accept**
1. Click **OK** to apply the changes
1. Restart the IIS service or the specific application pool

For detailed information about Extended Protection for Authentication, refer to the [Microsoft documentation on Extended Protection for Authentication Overview](https://docs.microsoft.com/en-us/iis/configuration/system.webserver/security/authentication/windowsauthentication/extendedprotection/).

**Note**: This configuration change maintains security while ensuring compatibility with the current `requests-gssapi` implementation. The EPA feature in "Accept" mode still provides protection against authentication relay attacks when supported by the client.

## Installation

- Allow the MD4 algorithm in `openssl.cnf`:

```bash
sudo sed -i "s/default = default_sect/\default = default_sect
legacy = legacy_sect/g" /etc/ssl/openssl.cnf && sudo sed -i "s/\[default_sect\]/\[default_sect\]
activate = 1
\[legacy_sect\]
activate = 1/g" /etc/ssl/openssl.cnf
```

- Install [certsrv](https://github.com/magnuswatn/certsrv) via pip (this module is already included in the Docker images):

```bash
pip install certsrv[ntlm]
```

- Modify the server configuration (`acme_srv/acme_srv.cfg`) and add the following parameters:

```ini
[CAhandler]
handler_file: examples/ca_handler/mscertsrv_ca_handler.py
host: <hostname>
user: <username>
password: <password>
ca_bundle: <filename>
auth_method: <basic|ntlm|gssapi>
template: <name>
allowed_domainlist: ["example.com", "*.example2.com"]
krb5_config: <path_to_individual>/krb5.conf
```

### Parameter Explanations

- **host** – The hostname of the system providing the Web Enrollment Service.
- **host_variable** *(optional)* – Name of the environment variable containing the host address (overridden if `host` is set in `acme_srv.cfg`).
- **user** – Username for accessing the service.
- **user_variable** *(optional)* – Name of the environment variable containing the username (overridden if `user` is set in `acme_srv.cfg`).
- **password** – Password for authentication.
- **password_variable** *(optional)* – Name of the environment variable containing the password (overridden if `password` is set in `acme_srv.cfg`).
- **ca_bundle** – CA certificate bundle in PEM format, required for validating the server certificate.
- **auth_method** – Authentication method (`basic`, `ntlm`, or `gssapi`).
- **krb5_config** *(optional)* – Path to an individual `krb5.conf` file.
- **template** – Certificate template used for enrollment.
- **allowed_domainlist** *(optional)* – List of allowed domain names for enrollment (JSON format).
- **enrollment_config_log** *(optional)* – Log enrollment parameters (default: `False`).
- **enrollment_config_log_skip_list** *(optional)* – List of enrollment parameters to exclude from logs (JSON format).

## Passing a Template from Client to Server

acme2certifier supports the the [Automated Certificate Management Environment (ACME) Profiles Extension draft](Support-for-ACME-profiling) allowing an acme-client to specify a `template` parameter to be submitted to the CA server.

The list of supported profiles must be configured in `acme_srv.cfg`

```config
[Order]
profiles: {"template1": "http://foo.bar/template1", "template2": "http://foo.bar/template2", "template3": "http://foo.bar/template3"}
```

Once enabled, a client can specify the template to be used as part of an order request. Below an example for lego:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" -d <fqdn> --http run --profile template2
```

The handler supports the [header_info_list feature](Pass-Information-from-ACME-Client-to-CA-Handler), allowing an ACME client to specify a template name during enrollment. To enable this feature, update `acme_srv.cfg`:

```ini
[Order]
header_info_list: ["HTTP_USER_AGENT"]
```

### Example Usage

- **acme.sh**:

```bash
docker exec -i acme-sh acme.sh --server http://<acme-srv> --issue -d <fqdn> --standalone --useragent template=foo --debug 3 --output-insecure
```

- **lego**:

```bash
docker run -i -v $PWD/lego:/.lego/ --rm --name lego goacme/lego --tls-skip-verify -s https://<acme-srv> -a --email "lego@example.com" --user-agent template=foo -d <fqdn> --http run
```

## EAB Profiling

This handler supports [EAB profiling](Enrollment-profiling-via-external-account-binding) to allow individual enrollment configurations per ACME account, as well as restrictions on CN and SANs in the CSR. To enable it, configure `acme_srv.cfg` as follows:

```ini
[EABhandler]
eab_handler_file: examples/eab_handler/kid_profile_handler.py
key_file: <profile_file>
eab_profiling: True

[CAhandler]
...
```

### Example Key File

```json
{
  "keyid_00": {
    "hmac": "V2VfbmVlZF9hbm90aGVyX3ZlcnkfX2xvbmdfaG1hY190b19jaGVja19lYWJfZm9yX2tleWlkXzAwX2FzX2xlZ29fZW5mb3JjZXNfYW5faG1hY19sb25nZXJfdGhhbl8yNTZfYml0cw",
    "cahandler": {
      "template": ["WebServerModified", "WebServer"],
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.local"]
    }
  },
  "keyid_01": {
    "hmac": "YW5vdXRoZXJfdmVyeV9sb25nX2htYWNfZm9yX2tleWlkXzAxX3doaWNoIHdpbGxfYmUgdXNlZF9kdXJpbmcgcmVncmVzc2lvbg",
    "cahandler": {
      "template": "WebServerModified",
      "allowed_domainlist": ["www.example.com", "www.example.org", "*.local"],
      "unknown_key": "unknown_value"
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

This setup ensures that individual accounts can have specific enrollment configurations and domain restrictions.
