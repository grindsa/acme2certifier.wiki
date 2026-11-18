<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Reporting and Housekeeping -->
<!-- wiki-category: Operations -->

# Reporting and Housekeeping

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

The `Housekeeping` class contains several methods for internal reporting and database maintenance.

## HTTP CLI endpoint

The `/housekeeping` HTTP route used by `a2c-cli` is **disabled for security reasons**. Remote-CLI will be re-developed from scratch an re-introduced in a later release.

Local scripts that import `Housekeeping` and call maintenance/report methods in-process (see below) are unaffected.

## In-process usage

To use it, you need to import the class into your script:

```python
from acme.housekeeping import Housekeeping
```

Then, create a corresponding context handler:

```python
with Housekeeping(LOGGER, DEBUG) as housekeeping:
```

- `LOGGER` is an instance of a `logging` object. It is recommended to use the `logger_setup()` method from `acme.helper` to create it:

```python
from acme.helper import logger_setup

LOGGER = logger_setup()
```

- `DEBUG` (True/False) - Enables or disables debug mode.

## Reporting

There are two methods for generating reports. Both methods return the report as a dictionary. Optionally, the reports can be saved to a file. The report name and format can be specified as shown below.

- `accountreport_get(report_format, report_name, nested)`: Generates a report containing a list of accounts along with corresponding orders, authorizations, and challenges.

  - `report_format`: Optional - `csv`/`json` - Specifies the report format (default: `csv`).
  - `nested`: Optional - `False`/`True` - Creates a nested JSON report structure (default: `False`).
  - `report_name`: Optional - Specifies the report file name (default: `account_report_YY-MM-DD-HHMM.<report_format>`).

- `certificatereport_get(report_format, report_name)`: Generates a report containing a list of certificates along with corresponding accounts and orders.

  - `report_format`: Optional - `csv`/`json` - Specifies the report format (default: `csv`).
  - `report_name`: Optional - Specifies the report file name.

Example reports and the database used to generate the reports can be found in the [examples/reports](../examples/reports) directory.

## Housekeeping

There are several methods for internal database maintenance.

- `certificate_cleanup(uts, purge, report_format, report_name)`: Identifies expired certificates from the `certificate` table. This method can either remove the X.509 object to reduce database size or delete the entire dataset. Optionally, a report of the selected certificates can be saved to a file.

  - `uts`: Optional - Unix timestamp to compare certificates against. If not specified, the current Unix timestamp will be used.
  - `purge`: Optional - `True`/`False`. If set to `True`, the entry is removed from the `certificate` table. If `False`, the X.509 object is overwritten with the string `"removed by acme2certifier"`. **Use this option carefully and back up `acme_srv.db` before cleaning your database.**
  - `report_format`: Optional - `csv`/`json` - Specifies the report format (default: `csv`).
  - `report_name`: Optional - Specifies the report file name.

- `order_invalidate(uts, report_format, report_name)`: Sets all expired orders to the "invalid" state. This method must be run regularly if the `expiry_check_disable` parameter is enabled in the `[orders]` section of `acme_srv.cfg`.

  - `uts`: Optional - Unix timestamp for order comparison. If not specified, the current Unix timestamp will be used.
  - `report_format`: Optional - `csv`/`json` - Specifies the report format (default: `csv`).
  - `report_name`: Optional - Specifies the report file name.

- `authorization_invalidate(uts, report_format, report_name)`: Sets all expired authorizations to the "invalid" state. This method must be run regularly if the `expiry_check_disable` parameter is enabled in the `[authorization]` section of `acme_srv.cfg`.

  - `uts`: Optional - Unix timestamp for authorization comparison. If not specified, the current Unix timestamp will be used.
  - `report_format`: Optional - `csv`/`json` - Specifies the report format (default: `csv`).
  - `report_name`: Optional - Specifies the report file name.

- `nonce_invalidate(uts, report_format)`: Expires and removes nonces based on a timestamp cutoff. The method compares nonce `created_at` values (stored as date strings in the database) against the provided Unix timestamp and selects all entries older than the calculated threshold. The threshold is `uts - validity`, where `validity` is configured in the `[Nonce]` section of `acme_srv.cfg`.

  - `uts`: Optional - Unix timestamp used as reference time. If not specified, the current Unix timestamp will be used. A `validity` of `0` disables the nonce cleanup.
