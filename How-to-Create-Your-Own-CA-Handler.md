<!-- markdownlint-disable MD013 -->

<!-- wiki-title: How to Create Your Own CA Handler -->
<!-- wiki-category: CA Handlers -->

# How to Create Your Own CA Handler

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

Built-in CA handlers ship as package modules. Prefer configuring them with `handler_module` (for example `acme2certifier.cahandlers.openssl_ca_handler`). For a custom out-of-tree handler, set `handler_module` to the **filesystem path** of the `.py` file The older `handler_file` option is **deprecated** but still supported; see [Upgrading](Upgrading-acme2certifier).

Creating your own CA handler should be straightforward. All you need to do is create a Python module with a `CAhandler` class that contains the following methods required by `acme2certifier`:

- **`enroll`**: Enrolls a new certificate from the CA server.
- **[`poll`](CA-Polling-to-Check-Pending-Enrollment-Requests)**: Polls a pending certificate request from the CA server.
- **`revoke`**: Revokes an existing certificate on the CA server.
- **[`trigger`](CA-Trigger)**: Processes triggers sent by the CA server.

The [`skeleton_ca_handler.py`](../acme2certifier/share/skeletons/ca_handler/skeleton_ca_handler.py) file provides a template that you can use to create customized CA handlers.

## Custom handlers: path or package

`handler_module` accepts either:

| Value | How it loads |
| --- | --- |
| Dotted import path | `importlib.import_module` (built-ins and installed packages) |
| Filesystem path (absolute, relative with `/`, or ending in `.py`) | Load from that file (recommended for customer handlers) |

**Out-of-tree / Docker volume (recommended for custom code):**

```ini
[CAhandler]
handler_module: /var/www/acme2certifier/volume/ca_handler.py
```

Place the file on the volume (or any readable path), fix imports to `from acme2certifier.acme_srv.helper import …`, and point `handler_module` at it. No package layout, no `PYTHONPATH` export.

**Built-in or installable package:**

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.openssl_ca_handler
# or: myorg.handlers.custom_ca_handler
```

Until **1.0**, `handler_file: /path/to/handler.py` still works but emits a deprecation warning — migrate to `handler_module` with the same path.

The following skeleton outlines the input parameters received by `acme2certifier`, as well as the expected return values:

```python
class CAhandler:
    """CA handler"""

    supports_trigger = False

    def __init__(self, debug=None, logger=None):
        """
        Input:
            debug - Debug mode (True/False)
            logger - Log handler
        """
        self.debug = debug
        self.logger = logger

    def __enter__(self):
        """Makes CAhandler a context manager"""
        return self

    def __exit__(self, *args):
        """Closes the connection at the end of the context"""
        pass

    def enroll(self, csr):
        """Enrolls a certificate"""
        # Input:
        #     csr - CSR in PKCS#10 format

        # Output (exactly one of the following outcomes):
        #   1. Issued:
        #        error=None, cert_bundle/cert_raw set, poll_identifier usually None
        #   2. Pending (CA needs later polling / manual approval):
        #        error=None, cert_bundle/cert_raw empty, poll_identifier REQUIRED
        #   3. Failed:
        #        error=set (non-empty), cert_bundle/cert_raw empty,
        #        poll_identifier optional/None
        #
        # poll_identifier is NOT required on success or failure. It is only the
        # async/pending handle used by ca_handler.poll() / a2c-cert-poll.
        # Do not raise for expected enrollment failures — return them via error.
        # Uncaught exceptions are treated as failures (error persisted, order invalid).

        self.logger.debug("Certificate.enroll()")
        ...
        self.logger.debug("Certificate.enroll() ended")
        return None, None, None, None

    def poll(self, cert_name, poll_identifier, csr):
        """Polls the status of a pending CSR and downloads certificates"""
        # Input:
        #     cert_name - Certificate resource name
        #     poll_identifier - Poll identifier
        #     csr - Certificate Signing Request

        # Output:
        #     error - Error message during certificate polling (None if no error occurred)
        #     cert_bundle - Certificate chain in PEM format
        #     cert_raw - Certificate in ASN.1 (binary) format, base64 encoded
        #     poll_identifier - Updated callback identifier for future lookups
        #     rejected - Indicates whether the request has been rejected by the CA administrator.

        self.logger.debug("CAhandler.poll()")
        ...
        return None, None, None, None, False

    def revoke(self, cert, rev_reason="unspecified", rev_date=None):
        """Revokes a certificate"""
        # Input:
        #     cert - Certificate in PEM format
        #     rev_reason - Revocation reason
        #     rev_date - Revocation date

        # Output:
        #     code - HTTP status code to be returned to the client
        #     message - Error message if applicable, None otherwise
        #     detail - Additional error details

        self.logger.debug(f"CAhandler.revoke({rev_reason}: {rev_date})")
        ...
        return 200, None, None

    def trigger(self, payload):
        """Processes triggers sent by the CA server"""
        # Input:
        #     payload - Payload content

        # Output:
        #     error - Error message (if something went wrong)
        #     cert_bundle - Certificate chain in PEM format
        #     cert_raw - Certificate in ASN.1 (binary) format, base64 encoded

        # Handlers that implement a real trigger must also set:
        #     supports_trigger = True
        # on the CAhandler class. Otherwise /trigger stays disabled even when
        # [Trigger] enabled = True in acme_srv.cfg. Built-in handlers with
        # supports_trigger=True: Certifier, OpenSSL.

        self.logger.debug("CAhandler.trigger()")
        ...
        self.logger.debug("CAhandler.trigger() ended with error: {0}".format(error))
        return (error, cert_bundle, cert_raw)
```

## Additional Customization

You can add additional methods as needed. Additionally, you can configure `acme_srv.cfg` to customize the behavior of the CA handler.

For further details, check [`acme2certifier.cahandlers.certifier_ca_handler`](../acme2certifier/cahandlers/certifier_ca_handler.py), especially the `_config_load()` method.
