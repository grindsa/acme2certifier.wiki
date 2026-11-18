<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Installation from PyPI on Apache2 (Ubuntu) -->
<!-- wiki-category: Installation -->

# Installation from PyPI on Apache2 (Ubuntu)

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

Install `acme2certifier` from PyPI into a virtualenv under `/var/www/acme2certifier` and serve it with Apache2 + `mod_wsgi`.

Tested on Ubuntu 24.04. Adapt package names as needed for other releases.

**Other install guides:** [Nginx on Ubuntu](Installation-on-Nginx-Running-on-Ubuntu-24.04) · [Nginx on Alma / RHEL](Installation-on-NGINX-Running-on-Alma-Linux-9)

## Automated install script

A ready-made script mirrors the steps below (WSGI or Django, HTTP + SSL):

[`examples/install_scripts/a2c-ubuntu-apache2.sh`](../examples/install_scripts/a2c-ubuntu-apache2.sh)

```bash
# from a checkout (install into the venv from the local tree):
chmod a+rx examples/install_scripts/a2c-ubuntu-apache2.sh
./examples/install_scripts/a2c-ubuntu-apache2.sh --mode wsgi --from-source

# from PyPI:
./examples/install_scripts/a2c-ubuntu-apache2.sh --mode wsgi
./examples/install_scripts/a2c-ubuntu-apache2.sh --mode django --version 0.45.dev1
./examples/install_scripts/a2c-ubuntu-apache2.sh --mode django --pre
```

| Option | Meaning |
| --- | --- |
| `--mode wsgi\|django` | DB backend + matching Apache vhosts (default: `wsgi`) |
| `--version VERSION` | `pip` pin (e.g. `0.45.dev1`) |
| `--pre` | allow pre-releases |
| `--from-source` | `pip install .` from the current checkout (into the venv) |

> **Devel / pre-release builds:** packages published as `X.Y.devN` are **not** installed by a plain `pip install acme2certifier`. Use an exact version or `--pre`.

The remainder of this guide is the manual equivalent of that script.

## 1. Install system packages

```bash
sudo apt-get update
sudo apt-get install -y \
  apache2 libapache2-mod-wsgi-py3 apache2-data \
  python3-venv python3-pip curl openssl \
  krb5-user libgssapi-krb5-2 libkrb5-3 python3-gssapi
```

Enable and confirm modules:

```bash
sudo a2enmod wsgi
sudo a2enmod ssl
sudo apache2ctl -M | grep -iE 'wsgi|ssl'
```

## 2. Create the application directory and venv

```bash
sudo mkdir -p /var/www/acme2certifier/volume
sudo python3 -m venv /var/www/acme2certifier/venv
sudo /var/www/acme2certifier/venv/bin/pip install -U pip
```

## 3. Install acme2certifier from PyPI

```bash
# WSGI / SQLite (default)
sudo /var/www/acme2certifier/venv/bin/pip install acme2certifier

# Django / external DB
sudo /var/www/acme2certifier/venv/bin/pip install 'acme2certifier[django]'

# pre-release example
sudo /var/www/acme2certifier/venv/bin/pip install 'acme2certifier==0.45.dev1'
# or: sudo /var/www/acme2certifier/venv/bin/pip install --pre acme2certifier
```

## 4. Deploy share files and Apache vhosts

```bash
SHARE=$(/var/www/acme2certifier/venv/bin/python -c \
  "import acme2certifier.share as s, pathlib; print(pathlib.Path(s.__file__).parent)")
A2C=$(/var/www/acme2certifier/venv/bin/python -c \
  "import acme2certifier, pathlib; print(pathlib.Path(acme2certifier.__file__).parent)")

sudo cp "$SHARE/acme_srv.cfg" /var/www/acme2certifier/acme_srv.cfg
sudo mkdir -p /var/www/acme2certifier/acme_srv
sudo ln -sfn /var/www/acme2certifier/acme_srv.cfg \
  /var/www/acme2certifier/acme_srv/acme_srv.cfg
```

**WSGI mode:**

```bash
sudo cp "$SHARE/acme2certifier_wsgi.py" /var/www/acme2certifier/
sudo cp "$SHARE/apache2/apache_wsgi.conf" \
  /etc/apache2/sites-available/acme2certifier.conf
sudo cp "$SHARE/apache2/apache_wsgi_ssl.conf" \
  /etc/apache2/sites-available/acme2certifier_ssl.conf
```

**Django mode:**

```bash
sudo ln -sfn "$A2C" /var/www/acme2certifier/acme2certifier
sudo cp "$SHARE/apache2/apache_django.conf" \
  /etc/apache2/sites-available/acme2certifier.conf
sudo cp "$SHARE/apache2/apache_django_ssl.conf" \
  /etc/apache2/sites-available/acme2certifier_ssl.conf
```

After package upgrades, re-copy `$SHARE/acme2certifier_wsgi.py` (WSGI mode) if the entrypoint changed.

## 5. Configure `acme_srv.cfg`

Edit `/var/www/acme2certifier/acme_srv.cfg`. Minimum useful settings:

```ini
[DEFAULT]
debug: False

[CAhandler]
handler_module: acme2certifier.cahandlers.openssl_ca_handler
# plus CA-specific options for your handler

[DBhandler]
handler: wsgi
# handler: django
dbfile: /var/www/acme2certifier/acme_srv.db
```

- CA handlers: [acme_srv.cfg](Configuration-options-for-acme2certifier), [Upgrading](Upgrading-acme2certifier).
- Prefer `handler:` in cfg (cfg wins over `ACME_SRV_DB_HANDLER`). Do not put the DB handler in `/etc/apache2/envvars`.

## 6. Point Apache at the venv and config

Packaged vhosts use `python-home=/var/www/acme2certifier/venv`. Ubuntu’s `mod_wsgi` does **not** support `WSGIDaemonProcess environ=`; set the config path in `/etc/apache2/envvars`:

```bash
echo 'export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg' | sudo tee -a /etc/apache2/envvars
echo 'export ACME2CERTIFIER_BASE_DIR=/var/www/acme2certifier' | sudo tee -a /etc/apache2/envvars
```

Example HTTP vhost (WSGI mode; also shipped as `share/apache2/apache_wsgi.conf`):

```apache
<VirtualHost *:80>
        DocumentRoot /var/www/acme2certifier/
        WSGIDaemonProcess acme_srv \
          python-home=/var/www/acme2certifier/venv \
          python-path=/var/www/acme2certifier
        WSGIProcessGroup acme_srv
        WSGIApplicationGroup %{GLOBAL}
        WSGIScriptAlias / /var/www/acme2certifier/acme2certifier_wsgi.py
        <Directory /var/www/acme2certifier>
        Require all granted
        </Directory>
</VirtualHost>
```

## 7. TLS certificate for the SSL vhost

The SSL vhost expects a PEM bundle at `/var/www/acme2certifier/volume/acme2certifier.pem` (key + leaf + intermediates):

```bash
# place your production PEM, or generate a lab self-signed bundle:
sudo openssl req -x509 -nodes -newkey rsa:2048 \
  -keyout /var/www/acme2certifier/volume/acme2certifier-key.pem \
  -out /var/www/acme2certifier/volume/acme2certifier-cert.pem \
  -days 365 -subj "/CN=localhost"
sudo sh -c 'cat /var/www/acme2certifier/volume/acme2certifier-cert.pem \
  /var/www/acme2certifier/volume/acme2certifier-key.pem \
  > /var/www/acme2certifier/volume/acme2certifier.pem'
```

## 8. Django mode extras

If `handler: django`:

1. Set Django env vars — see **[Django deployment environment variables](Django-deployment-environment-variables)**. On Apache, export `ACME2CERTIFIER_ALLOWED_HOSTS` **before** install (or edit `/etc/apache2/envvars` afterward); the install script persists both `ACME2CERTIFIER_SECRET_KEY` and `ACME2CERTIFIER_ALLOWED_HOSTS` into envvars.
1. Apply schema and fixtures (manual install; the automated script does this when `--mode django`):

```bash
export ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
export ACME2CERTIFIER_BASE_DIR=/var/www/acme2certifier
export ACME2CERTIFIER_ALLOWED_HOSTS="acme.example.com,127.0.0.1"
export ACME2CERTIFIER_SECRET_KEY="$(/var/www/acme2certifier/venv/bin/a2c-django-secret-keygen)"
sudo -E /var/www/acme2certifier/venv/bin/a2c-manage migrate
sudo -E /var/www/acme2certifier/venv/bin/a2c-manage loaddata status
```

Full MariaDB/PostgreSQL/SQL Server details: [Support for External Databases](Support-for-External-Databases).

## 9. Permissions and enable sites

```bash
sudo chown -R www-data:www-data /var/www/acme2certifier
sudo a2dissite 000-default.conf || true
sudo a2dissite default-ssl.conf || true
sudo a2ensite acme2certifier.conf
sudo a2ensite acme2certifier_ssl.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

On startup, the error log should include:

```text
Using DB handler 'wsgi' (acme2certifier.dbhandlers.wsgi_handler) selected via cfg ...
```

```bash
sudo tail -n 50 /var/log/apache2/error.log
curl -sS http://127.0.0.1/directory
```

## Upgrading

```bash
sudo /var/www/acme2certifier/venv/bin/pip install -U acme2certifier
# or pin: ... install 'acme2certifier==0.45.dev2'

SHARE=$(/var/www/acme2certifier/venv/bin/python -c \
  "import acme2certifier.share as s, pathlib; print(pathlib.Path(s.__file__).parent)")
sudo cp "$SHARE/acme2certifier_wsgi.py" /var/www/acme2certifier/   # WSGI mode
sudo systemctl restart apache2
```

## Related

- Install script: [`a2c-ubuntu-apache2.sh`](../examples/install_scripts/a2c-ubuntu-apache2.sh)
- [Nginx + uWSGI (Ubuntu)](Installation-on-Nginx-Running-on-Ubuntu-24.04)
- [Nginx + uWSGI (Alma / RHEL)](Installation-on-NGINX-Running-on-Alma-Linux-9)
- [acme_srv.cfg options](Configuration-options-for-acme2certifier)
- [Security break-glass gate](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK)
- [Upgrading](Upgrading-acme2certifier)
- [Support for External Databases (Django)](Support-for-External-Databases)
- [Django deployment environment variables](Django-deployment-environment-variables)
- [DEB installation](DEB-Installation-on-Ubuntu-Debian)
