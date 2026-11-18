<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: DEB Installation on Ubuntu / Debian -->
<!-- wiki-category: Installation -->

# DEB Installation on Ubuntu / Debian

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

The Debian package is webserver-agnostic and supports **WSGI** or **Django** with **Apache2** or **Nginx**.

## Recommended: install script

Use [`examples/install_scripts/a2c-deb.sh`](../examples/install_scripts/a2c-deb.sh) after you have a `.deb` (from a [release](https://github.com/grindsa/acme2certifier/releases) or a local `dpkg-buildpackage`).

```bash
# Apache2 + WSGI (default)
sudo ./examples/install_scripts/a2c-deb.sh --deb ../acme2certifier_<version>-1_all.deb

# Apache2 + Django
sudo ./examples/install_scripts/a2c-deb.sh \
  --deb ../acme2certifier_<version>-1_all.deb \
  --mode django \
  --webserver apache2

# Nginx + uWSGI + Django
sudo ./examples/install_scripts/a2c-deb.sh \
  --deb ../acme2certifier_<version>-1_all.deb \
  --mode django \
  --webserver nginx

# After changing volume/cfg in place (lab/CI): sync and restart
sudo ./examples/install_scripts/a2c-deb.sh restart nginx \
  --volume-dir /path/to/volume
```

| Switch | Values | Default |
| --- | --- | --- |
| `-d` / `--deb` | path to `.deb` | auto: `./` / `../` / data-dir |
| `-m` / `--mode` | `wsgi` | `django` | `wsgi` |
| `-w` / `--webserver` | `apache2` | `nginx` | `apache2` |
| `--restart` / `restart` | — | sync volume/cfg and restart services (no reinstall) |
| `--volume-dir DIR` | path | `/tmp/acme2certifier/volume` when present |
| `--no-ssl` | — | SSL vhosts enabled |
| `--skip-pkcs12` | — | installs `requests-pkcs12` via pip |

The script installs web-server packages, installs the `.deb`, deploys configs from `/var/www/acme2certifier/share/`, sets `[DBhandler] handler:` to the chosen mode, optionally generates a lab TLS cert, runs Django migrations when `--mode django`, and starts the services.

For **`--mode django`**, export `ACME2CERTIFIER_ALLOWED_HOSTS` before running the script; it is persisted to `/etc/apache2/envvars` (Apache2) or `${APP_ROOT}/acme2certifier.ini` (Nginx). See [Django deployment environment variables](Django-deployment-environment-variables).

Config file: `/var/www/acme2certifier/acme_srv.cfg`. Then configure your CA handler ([acme_srv.cfg](Configuration-options-for-acme2certifier), [certifier](CA-Handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier)).

Smoke test:

```bash
curl -sS http://127.0.0.1/directory
```

For **pip/venv** installs (no `.deb`), use [`a2c-ubuntu-apache2.sh`](../examples/install_scripts/a2c-ubuntu-apache2.sh) or [`a2c-ubuntu-nginx.sh`](../examples/install_scripts/a2c-ubuntu-nginx.sh) instead.

______________________________________________________________________

## Manual installation with Apache2

1. Download the latest [DEB package](https://github.com/grindsa/acme2certifier/releases).
2. Install `acme2certifier` and Apache2 packages:

   ```bash
   sudo apt-get install -y apache2 apache2-data libapache2-mod-wsgi-py3
   sudo apt-get install -y ../acme2certifier_<version>-1_all.deb
   ```

3. Copy and activate the Apache2 configuration (WSGI example):

   ```bash
   sudo cp /var/www/acme2certifier/share/apache2/apache_wsgi.conf /etc/apache2/sites-available/acme2certifier.conf
   sudo a2ensite acme2certifier
   ```

   For Django, use `share/apache2/apache_django.conf` (and the `_ssl` variants as needed). Ensure `/var/www/acme2certifier/acme2certifier` links to the installed package (the package `postinst` creates this symlink).

4. Copy and activate the Apache2 SSL configuration file (optional):

   ```bash
   sudo cp /var/www/acme2certifier/share/apache2/apache_wsgi_ssl.conf /etc/apache2/sites-available/acme2certifier_ssl.conf
   sudo a2ensite acme2certifier_ssl
   ```

5. Create or edit `/var/www/acme2certifier/acme_srv.cfg` (sample is shipped with the package).
6. Modify the [configuration file](Configuration-options-for-acme2certifier) according to your needs.
7. Configure the CA handler as needed. [Example for Insta Certifier](CA-Handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier).
8. Enable and start the Apache2 service:

   ```bash
   sudo systemctl enable apache2.service
   sudo systemctl start apache2.service
   ```

9. Test the server by accessing the directory resource:

   ```bash
   curl http://<your-server-name>/directory
   ```

   Expected response:

   ```json
   {
     "newAccount": "http://127.0.0.1:8000/acme_srv/newaccount",
     "fa8b347d3849421ebc4b234205418805": "https://community.letsencrypt.org/t/adding-random-entries-to-the-directory/33417",
     "keyChange": "http://127.0.0.1:8000/acme_srv/key-change",
     "newNonce": "http://127.0.0.1:8000/acme_srv/newnonce",
     "meta": {
       "home": "https://github.com/grindsa/acme2certifier",
       "author": "grindsa <grindelsack@gmail.com>"
     },
     "newOrder": "http://127.0.0.1:8000/acme_srv/neworders",
     "revokeCert": "http://127.0.0.1:8000/acme_srv/revokecert"
   }
   ```

10. Try enrolling a certificate using your favorite ACME client. If something does not work, enable debugging in `/var/www/acme2certifier/acme_srv.cfg` and check `/var/log/apache2/error.log` for errors.

## Manual installation with Nginx

1. Download the latest [DEB package](https://github.com/grindsa/acme2certifier/releases).
2. Install `acme2certifier` and Nginx packages:

   ```bash
   sudo apt-get install -y nginx uwsgi uwsgi-plugin-python3
   sudo apt-get install -y ../acme2certifier_<version>-1_all.deb
   ```

3. Activate the Nginx configuration (uWSGI socket is `/run/uwsgi/acme.sock`):

   ```bash
   sudo cp /var/www/acme2certifier/share/nginx/nginx_acme_srv.conf /etc/nginx/sites-available/acme_srv.conf
   sudo rm /etc/nginx/sites-enabled/default
   sudo ln -s /etc/nginx/sites-available/acme_srv.conf /etc/nginx/sites-enabled/acme_srv.conf
   ```

4. Copy the uWSGI configuration:

   ```bash
   sudo cp /var/www/acme2certifier/share/nginx/acme2certifier.ini /var/www/acme2certifier
   ```

   For Django, set `module = acme2certifier.django_project.wsgi:application` in that ini (the install script does this when `--mode django`).

5. Install the systemd unit shipped with the package (or create one). The unit uses `RuntimeDirectory=uwsgi` so `/run/uwsgi` exists for the socket:

   ```bash
   sudo cp /var/www/acme2certifier/share/nginx/acme2certifier.service /etc/systemd/system/acme2certifier.service
   ```

   Alternatively, create the service file manually:

   ```bash
   sudo cat <<EOT > /etc/systemd/system/acme2certifier.service
   [Unit]
   Description=uWSGI instance to serve acme2certifier
   After=network.target

   [Service]
   User=www-data
   Group=www-data
   WorkingDirectory=/var/www/acme2certifier
   RuntimeDirectory=uwsgi
   Environment="PYTHONPATH=/var/www/acme2certifier"
   Environment="PATH=/var/www/acme2certifier:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
   Environment="ACME_SRV_CONFIGFILE=/var/www/acme2certifier/acme_srv.cfg"
   ExecStartPre=/usr/bin/a2c-schema-update
   ExecStart=uwsgi --ini /var/www/acme2certifier/acme2certifier.ini

   [Install]
   WantedBy=multi-user.target
   EOT
   ```

6. Enable and start the `acme2certifier` service:

   ```bash
   sudo systemctl start acme2certifier
   sudo systemctl enable acme2certifier
   ```

7. Enable and start Nginx:

   ```bash
   sudo systemctl start nginx
   sudo systemctl enable nginx
   ```

8. Test the server by accessing the directory resource:

   ```bash
   curl http://<your-server-name>/directory
   ```

   Expected response:

   ```json
   {
     "newAccount": "http://127.0.0.1:8000/acme_srv/newaccount",
     "fa8b347d3849421ebc4b234205418805": "https://community.letsencrypt.org/t/adding-random-entries-to-the-directory/33417",
     "keyChange": "http://127.0.0.1:8000/acme_srv/key-change",
     "newNonce": "http://127.0.0.1:8000/acme_srv/newnonce",
     "meta": {
       "home": "https://github.com/grindsa/acme2certifier",
       "author": "grindsa <grindelsack@gmail.com>"
     },
     "newOrder": "http://127.0.0.1:8000/acme_srv/neworders",
     "revokeCert": "http://127.0.0.1:8000/acme_srv/revokecert"
   }
   ```

9. Try enrolling a certificate using your favorite ACME client. If something does not work, enable debugging in `/var/www/acme2certifier/acme_srv.cfg` and check `/var/log/nginx/error.log` for errors.

## Related

- [Security break-glass gate](Security-break-glass-gate-ACME2CERTIFIER_I_KNOW_THE_RISK) (`ACME2CERTIFIER_I_KNOW_THE_RISK` for Apache2 / nginx)
- [Django deployment environment variables](Django-deployment-environment-variables)
- [acme_srv.cfg options](Configuration-options-for-acme2certifier)
- [Upgrading](Upgrading-acme2certifier)
