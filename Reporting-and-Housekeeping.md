<!-- markdownlint-disable MD013 -->

<!-- wiki-title: Reporting and Housekeeping -->

# Reporting and Housekeeping

<table align="right"><tr><td valign="top"><p><strong>Navigation</strong></p><ul><li><a href="Home">Home</a></li><li><strong>Other</strong><ul><li><a href="ACME-CA-handler">ACME CA handler</a></li><li><a href="Asynchronous-Mode-async_mode-in-acme2certifier">Asynchronous Mode (`async_mode`) in acme2certifier</a></li><li><a href="CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System">CA Handler for an OpenSSL-based CA Stored on Local File System</a></li><li><a href="CA-handler-for-Digicert-CertCentral">CA handler for Digicert CertCentral</a></li><li><a href="CA-handler-for-EJBCA">CA handler for EJBCA</a></li><li><a href="CA-handler-for-Entrust-ECS-Enterprise">CA handler for Entrust ECS Enterprise</a></li><li><a href="CA-handler-for-Insta">CA handler for Insta</a></li><li><a href="CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service">CA Handler for Microsoft Certification Authority Web Enrollment Service</a></li><li><a href="CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE">CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)</a></li><li><a href="CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager">CA Handler for NetGuard Certificate Lifecycle Manager</a></li><li><a href="CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier">CA handler for NetGuard Certificate Manager and Insta Certifier</a></li><li><a href="CA-Handler-for-OpenXPKI">CA Handler for OpenXPKI</a></li><li><a href="CA-Handler-for-XCA">CA Handler for XCA</a></li><li><a href="CA-handler-using-CMPv2-protocol">CA handler using CMPv2 protocol</a></li><li><a href="CA-handler-using-EST-protocol">CA handler using EST protocol</a></li><li><a href="CA-Polling-to-Check-Pending-Enrollment-Requests">CA Polling to Check Pending Enrollment Requests</a></li><li><a href="CA-Trigger">CA Trigger</a></li><li><a href="Configuration-options-for-acme2certifier">Configuration options for acme2certifier</a></li><li><a href="Containerized-installation">Containerized installation</a></li><li><a href="Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django">Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django</a></li><li><a href="DEB-Installation-on-Ubuntu-22.04">DEB Installation on Ubuntu 22.04</a></li><li><a href="Enrollment-of-End-User-Certificates-according-to-RFC8823">Enrollment of End-User Certificates according to RFC8823</a></li><li><a href="Enrollment-profiling-via-external-account-binding">Enrollment profiling via external account binding</a></li><li><a href="Example-commands-for-acme-clients">Example commands for acme clients</a></li><li><a href="External-Account-Binding">External Account Binding</a></li><li><a href="Hashicorp-Vault-PKI-CA-handler">Hashicorp Vault PKI CA-handler</a></li><li><a href="Hooks">Hooks</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9">How to build an acme2certifier cluster on Alma Linux 9</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Ubuntu-22.04">How to build an acme2certifier cluster on Ubuntu 22.04</a></li><li><a href="How-to-contribute-to-this-project">How to contribute to this project</a></li><li><a href="How-to-Create-Your-Own-CA-Handler">How to Create Your Own CA Handler</a></li><li><a href="Installation-on-Apache2-Running-on-Ubuntu-22.04">Installation on Apache2 Running on Ubuntu 22.04</a></li><li><a href="Installation-on-NGINX-Running-on-Alma-Linux-9">Installation on NGINX Running on Alma Linux 9</a></li><li><a href="Installation-on-Nginx-Running-on-Ubuntu-22.04">Installation on Nginx Running on Ubuntu 22.04</a></li><li><a href="Pass-Information-from-ACME-Client-to-CA-Handler">Pass Information from ACME Client to CA Handler</a></li><li><a href="Prevalidated-Domain-List-Feature-for-ACME-Authorization">Prevalidated Domain List Feature for ACME Authorization</a></li><li><a href="Proxy-Support-in-acme2certifier">Proxy Support in acme2certifier</a></li><li><a href="Reporting-and-Housekeeping">Reporting and Housekeeping</a></li><li><a href="RPM-Installation-on-AlmaLinux-9">RPM Installation on AlmaLinux 9</a></li><li><a href="SOAP-CA-Handler-Prototype">SOAP CA Handler Prototype</a></li><li><a href="Support-for-ACME-profiling">Support for ACME profiling</a></li><li><a href="Support-for-External-Databases">Support for External Databases</a></li><li><a href="Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges">Support for TNAuthList Identifier and tkauth-01 Challenges</a></li><li><a href="Upgrading-acme2certifier">Upgrading acme2certifier</a></li><li><a href="Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments">Using cert manager to enroll certificate in Kubernetes environments</a></li></ul></li></ul></td></tr></table>

The `Housekeeping` class contains several methods for internal reporting and database maintenance.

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
