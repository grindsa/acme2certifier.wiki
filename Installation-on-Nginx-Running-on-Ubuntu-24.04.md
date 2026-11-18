<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Installation on Nginx Running on Ubuntu 24.04 -->
<!-- wiki-category: Installation -->

# Installation on Nginx Running on Ubuntu 24.04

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

Install `acme2certifier` from PyPI into a virtualenv under `/var/www/acme2certifier` and serve it with Nginx + uWSGI.

**Other install guides:** [Apache2 on Ubuntu](Installation-from-PyPI-on-Apache2-Ubuntu) · [Nginx on Alma / RHEL](Installation-on-NGINX-Running-on-Alma-Linux-9)

## Automated install script

[`examples/install_scripts/a2c-ubuntu-nginx.sh`](../examples/install_scripts/a2c-ubuntu-nginx.sh)

```bash
chmod a+rx examples/install_scripts/a2c-ubuntu-nginx.sh
./examples/install_scripts/a2c-ubuntu-nginx.sh --mode wsgi --from-source
./examples/install_scripts/a2c-ubuntu-nginx.sh --mode wsgi
./examples/install_scripts/a2c-ubuntu-nginx.sh --mode django --version 0.45.dev1
```

| Option | Meaning |
| --- | --- |
| `--mode wsgi\|django` | DB backend + matching uWSGI `module` (default: `wsgi`) |
| `--version VERSION` | `pip` pin |
| `--pre` | allow pre-releases |
| `--from-source` | `pip install .` from the current checkout (into the venv) |

The remainder of this guide is the manual equivalent of that script.

## 1. Install system packages

```bash
sudo apt-get update
sudo apt-get install -y \
  nginx uwsgi uwsgi-plugin-python3 \
  python3-venv python3-pip curl openssl \
  krb5-user libgssapi-krb5-2 libkrb5-3 python3-gssapi
```

## 2. Create app root and venv

```bash
sudo mkdir -p /var/www/acme2certifier/volume
sudo python3 -m venv /var/www/acme2certifier/venv
sudo /var/www/acme2certifier/venv/bin/pip install -U pip
```

## 3. Install acme2certifier

```bash
sudo /var/www/acme2certifier/venv/bin/pip install acme2certifier
# Django: sudo ... pip install 'acme2certifier[django]'
# pre-release: sudo ... pip install 'acme2certifier==0.45.dev1'
```

## 4. Deploy config and WSGI entry

```bash
SHARE=$(/var/www/acme2certifier/venv/bin/python -c \
  "import acme2certifier.share as s, pathlib; print(pathlib.Path(s.__file__).parent)")
A2C=$(/var/www/acme2certifier/venv/bin/python -c \
  "import acme2certifier, pathlib; print(pathlib.Path(acme2certifier.__file__).parent)")

sudo cp "$SHARE/acme_srv.cfg" /var/www/acme2certifier/acme_srv.cfg
sudo mkdir -p /var/www/acme2certifier/acme_srv
sudo ln -sfn /var/www/acme2certifier/acme_srv.cfg \
  /var/www/acme2certifier/acme_srv/acme_srv.cfg

# set handler: wsgi  or  handler: django  under [DBhandler]
```

**WSGI mode:**

```bash
sudo cp "$SHARE/acme2certifier_wsgi.py" /var/www/acme2certifier/
# uWSGI module = acme2certifier_wsgi:application
```

**Django mode:**

Export hostnames before migrate (or use the install script — see [Django deployment environment variables](Django-deployment-environment-variables)):

```bash
sudo ln -sfn "$A2C" /var/www/acme2certifier/acme2certifier
# uWSGI module = acme2certifier.django_project.wsgi:application
export ACME2CERTIFIER_ALLOWED_HOSTS="acme.example.com,127.0.0.1"
sudo /var/www/acme2certifier/venv/bin/a2c-manage migrate
sudo /var/www/acme2certifier/venv/bin/a2c-manage loaddata status
```

Set `handler_module` for your CA in `acme_srv.cfg` (see [acme_srv.cfg](Configuration-options-for-acme2certifier)).

## 5. uWSGI ini

Create `/var/www/acme2certifier/acme2certifier.ini` (socket under DocumentRoot, user `www-data`, venv via `virtualenv`):

```ini
[uwsgi]
plugins = python3
virtualenv = /var/www/acme2certifier/venv
chdir = /var/www/acme2certifier
module = acme2certifier_wsgi:application
# django: module = acme2certifier.django_project.wsgi:application
master = true
processes = 5
uid = www-data
gid = www-data
socket = /var/www/acme2certifier/acme.sock
chown-socket = www-data
chmod-socket = 660
vacuum = true
die-on-term = true
disable-logging = true
enable-threads = true
env = ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
env = ACME2CERTIFIER_BASE_DIR=/var/www/acme2certifier
# django only (or set ACME2CERTIFIER_ALLOWED_HOSTS before a2c-ubuntu-nginx.sh --mode django):
# env = ACME2CERTIFIER_SECRET_KEY="…"
# env = ACME2CERTIFIER_ALLOWED_HOSTS="acme.example.com,127.0.0.1"
```

See [Django deployment environment variables](Django-deployment-environment-variables) for persistence and post-install edits.

## 6. Nginx HTTP + SSL sites

Copy packaged configs and point the upstream socket at DocumentRoot:

```bash
sudo cp "$SHARE/nginx/nginx_acme_srv.conf" /etc/nginx/sites-available/acme_srv.conf
sudo cp "$SHARE/nginx/nginx_acme_srv_ssl.conf" /etc/nginx/sites-available/acme_srv_ssl.conf
sudo sed -i 's|/run/uwsgi/acme.sock|/var/www/acme2certifier/acme.sock|g' \
  /etc/nginx/sites-available/acme_srv.conf \
  /etc/nginx/sites-available/acme_srv_ssl.conf

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sfn /etc/nginx/sites-available/acme_srv.conf /etc/nginx/sites-enabled/acme_srv.conf
sudo ln -sfn /etc/nginx/sites-available/acme_srv_ssl.conf /etc/nginx/sites-enabled/acme_srv_ssl.conf
```

TLS files expected by the SSL server block:

- `/var/www/acme2certifier/volume/acme2certifier_cert.pem`
- `/var/www/acme2certifier/volume/acme2certifier_key.pem`

## 7. systemd unit for uWSGI

```bash
sudo tee /etc/systemd/system/acme2certifier.service >/dev/null <<'EOF'
[Unit]
Description=uWSGI instance to serve acme2certifier
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/acme2certifier
Environment=PATH=/var/www/acme2certifier/venv/bin:/usr/bin
Environment=ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg
Environment=ACME2CERTIFIER_BASE_DIR=/var/www/acme2certifier
ExecStart=/usr/bin/uwsgi --ini /var/www/acme2certifier/acme2certifier.ini
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

## 8. Permissions and start

```bash
sudo chown -R www-data:www-data /var/www/acme2certifier
sudo nginx -t
sudo systemctl daemon-reload
sudo systemctl enable --now acme2certifier nginx
sudo systemctl restart acme2certifier nginx
curl -sS http://127.0.0.1/directory
```

## Related

- Install script: [`a2c-ubuntu-nginx.sh`](../examples/install_scripts/a2c-ubuntu-nginx.sh)
- [Apache2 + mod_wsgi (Ubuntu / PyPI)](Installation-from-PyPI-on-Apache2-Ubuntu)
- [Nginx on Alma / RHEL](Installation-on-NGINX-Running-on-Alma-Linux-9)
- [Support for External Databases (Django)](Support-for-External-Databases)
- [Django deployment environment variables](Django-deployment-environment-variables)
- [acme_srv.cfg options](Configuration-options-for-acme2certifier)
- [Security break-glass gate](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK)
- [Upgrading](Upgrading-acme2certifier)
