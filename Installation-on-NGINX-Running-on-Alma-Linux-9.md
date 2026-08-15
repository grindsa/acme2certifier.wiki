<!-- markdownlint-disable MD013 MD014 MD029 -->

<!-- wiki-title: Installation on NGINX Running on Alma Linux 9 -->

# Installation on NGINX Running on Alma Linux 9

<table align="right"><tr><td valign="top"><p><strong>Navigation</strong></p><ul><li><a href="Home">Home</a></li><li><strong>Other</strong><ul><li><a href="ACME-CA-handler">ACME CA handler</a></li><li><a href="Asynchronous-Mode-async_mode-in-acme2certifier">Asynchronous Mode (`async_mode`) in acme2certifier</a></li><li><a href="CA-Handler-for-an-OpenSSL-based-CA-Stored-on-Local-File-System">CA Handler for an OpenSSL-based CA Stored on Local File System</a></li><li><a href="CA-handler-for-Digicert-CertCentral">CA handler for Digicert CertCentral</a></li><li><a href="CA-handler-for-EJBCA">CA handler for EJBCA</a></li><li><a href="CA-handler-for-Entrust-ECS-Enterprise">CA handler for Entrust ECS Enterprise</a></li><li><a href="CA-handler-for-Insta">CA handler for Insta</a></li><li><a href="CA-Handler-for-Microsoft-Certification-Authority-Web-Enrollment-Service">CA Handler for Microsoft Certification Authority Web Enrollment Service</a></li><li><a href="CA-Handler-for-Microsoft-Windows-Client-Certificate-Enrollment-Protocol-MS-WCCE">CA Handler for Microsoft Windows Client Certificate Enrollment Protocol (MS-WCCE)</a></li><li><a href="CA-Handler-for-NetGuard-Certificate-Lifecycle-Manager">CA Handler for NetGuard Certificate Lifecycle Manager</a></li><li><a href="CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier">CA handler for NetGuard Certificate Manager and Insta Certifier</a></li><li><a href="CA-Handler-for-OpenXPKI">CA Handler for OpenXPKI</a></li><li><a href="CA-Handler-for-XCA">CA Handler for XCA</a></li><li><a href="CA-handler-using-CMPv2-protocol">CA handler using CMPv2 protocol</a></li><li><a href="CA-handler-using-EST-protocol">CA handler using EST protocol</a></li><li><a href="CA-Polling-to-Check-Pending-Enrollment-Requests">CA Polling to Check Pending Enrollment Requests</a></li><li><a href="CA-Trigger">CA Trigger</a></li><li><a href="Configuration-options-for-acme2certifier">Configuration options for acme2certifier</a></li><li><a href="Containerized-installation">Containerized installation</a></li><li><a href="Containerized-Installation-Using-Apache2-or-Nginx-as-Web-Server-with-WSGI-or-Django">Containerized Installation Using Apache2 or Nginx as Web Server with WSGI or Django</a></li><li><a href="DEB-Installation-on-Ubuntu-22.04">DEB Installation on Ubuntu 22.04</a></li><li><a href="Enrollment-of-End-User-Certificates-according-to-RFC8823">Enrollment of End-User Certificates according to RFC8823</a></li><li><a href="Enrollment-profiling-via-external-account-binding">Enrollment profiling via external account binding</a></li><li><a href="Example-commands-for-acme-clients">Example commands for acme clients</a></li><li><a href="External-Account-Binding">External Account Binding</a></li><li><a href="Hashicorp-Vault-PKI-CA-handler">Hashicorp Vault PKI CA-handler</a></li><li><a href="Hooks">Hooks</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Alma-Linux-9">How to build an acme2certifier cluster on Alma Linux 9</a></li><li><a href="How-to-build-an-acme2certifier-cluster-on-Ubuntu-22.04">How to build an acme2certifier cluster on Ubuntu 22.04</a></li><li><a href="How-to-contribute-to-this-project">How to contribute to this project</a></li><li><a href="How-to-Create-Your-Own-CA-Handler">How to Create Your Own CA Handler</a></li><li><a href="Installation-on-Apache2-Running-on-Ubuntu-22.04">Installation on Apache2 Running on Ubuntu 22.04</a></li><li><a href="Installation-on-NGINX-Running-on-Alma-Linux-9">Installation on NGINX Running on Alma Linux 9</a></li><li><a href="Installation-on-Nginx-Running-on-Ubuntu-22.04">Installation on Nginx Running on Ubuntu 22.04</a></li><li><a href="Pass-Information-from-ACME-Client-to-CA-Handler">Pass Information from ACME Client to CA Handler</a></li><li><a href="Prevalidated-Domain-List-Feature-for-ACME-Authorization">Prevalidated Domain List Feature for ACME Authorization</a></li><li><a href="Proxy-Support-in-acme2certifier">Proxy Support in acme2certifier</a></li><li><a href="Reporting-and-Housekeeping">Reporting and Housekeeping</a></li><li><a href="RPM-Installation-on-AlmaLinux-9">RPM Installation on AlmaLinux 9</a></li><li><a href="SOAP-CA-Handler-Prototype">SOAP CA Handler Prototype</a></li><li><a href="Support-for-ACME-profiling">Support for ACME profiling</a></li><li><a href="Support-for-External-Databases">Support for External Databases</a></li><li><a href="Support-for-TNAuthList-Identifier-and-tkauth-01-Challenges">Support for TNAuthList Identifier and tkauth-01 Challenges</a></li><li><a href="Upgrading-acme2certifier">Upgrading acme2certifier</a></li><li><a href="Using-cert-manager-to-enroll-certificate-in-Kubernetes-environments">Using cert manager to enroll certificate in Kubernetes environments</a></li></ul></li></ul></td></tr></table>

The setup is designed so that uWSGI serves `acme2certifier`, while NGINX acts as a reverse proxy for better connection handling.

A [ready-made shell script](../examples/install_scripts/a2c-centos9-nginx.sh) performing the tasks below can be found in the `examples/install_scripts` directory.

## 1. Download and Extract the Archive

```bash
cd /tmp
curl https://codeload.github.com/grindsa/acme2certifier/tar.gz/refs/heads/master -o a2c-master.tgz
tar xvfz a2c-master.tgz
cd /tmp/acme2certifier-master
```

## 2. Install Required Packages

```bash
sudo yum install -y epel-release
sudo yum update -y
sudo yum install -y python-pip nginx python3-uwsgidecorators.x86_64 tar uwsgi-plugin-python3 policycoreutils-python-utils
```

## 3. Set Up the Project Directory

```bash
sudo mkdir /opt/acme2certifier
```

## 4. Install Required Python Modules

```bash
sudo pip install -r /opt/acme2certifier/requirements.txt
```

## 5. Configure `acme2certifier`

1. Create a configuration file `acme_srv.cfg` in `/opt/acme2certifier/acme_srv/`, or use the example stored in the `examples` directory.
1. Modify the [configuration file](Configuration-options-for-acme2certifier) according to your needs.
1. Set the `handler_file` parameter in `acme_srv.cfg`, or copy the appropriate CA handler from `/opt/acme2certifier/examples/ca_handler/` to `/opt/acme2certifier/acme_srv/ca_handler.py`.
1. Configure the connection to your CA server. [Example for Insta Certifier](CA-handler-for-NetGuard-Certificate-Manager-and-Insta-Certifier).

## 6. Activate the WSGI Database Handler

```bash
sudo cp /opt/acme2certifier/examples/db_handler/wsgi_handler.py /opt/acme2certifier/acme_srv/db_handler.py
```

## 7. Copy the WSGI Application File

```bash
sudo cp /opt/acme2certifier/examples/acme2certifier_wsgi.py /opt/acme2certifier/
```

## 8. Set Correct Permissions

```bash
sudo chmod a+x /opt/acme2certifier/acme_srv
sudo chown -R nginx /opt/acme2certifier/acme_srv
```

## 9. Test `acme2certifier` by Starting the Application

```bash
cd /opt/acme2certifier
sudo uwsgi --http-socket :8000 --plugin python3 --wsgi-file acme2certifier_wsgi.py
```

## 10. Verify Directory Access

Run the following command in a parallel session to confirm that everything is working:

```bash
curl http://127.0.0.1:8000/directory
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

## 11. Set Up uWSGI

1. Create a uWSGI configuration file, or use the one stored in `examples/nginx`:

```bash
sudo cp examples/nginx/acme2certifier.ini /opt/acme2certifier
```

2. Enable the Python3 module in the uWSGI configuration file:

```bash
echo "plugins = python3" | sudo tee -a examples/nginx/acme2certifier.ini
```

3. Create a Systemd Unit File for uWSGI, or use the one in `examples/nginx`:

```bash
sudo cp examples/nginx/uwsgi.service /etc/systemd/system/
sudo systemctl enable uwsgi.service
```

4. Start uWSGI as a service:

```bash
sudo systemctl start uwsgi
```

## 12. Configure NGINX as a Reverse Proxy

1. Use the example stored in `examples/nginx` and modify it as needed:

```bash
sudo cp examples/nginx/nginx_acme.conf /etc/nginx/conf.d/acme.conf
```

2. Restart NGINX:

```bash
sudo systemctl restart nginx
```

## 13. Adapt SELinux Configuration

Apply a customized policy to allow NGINX to communicate with uWSGI over Unix sockets:

```bash
sudo checkmodule -M -m -o acme2certifier.mod examples/nginx/acme2certifier.te
sudo semodule_package -o acme2certifier.pp -m acme2certifier.mod
sudo semodule -i acme2certifier.pp
```

## 14. Test the Server

```bash
curl http://<your-server-name>/directory
```

The above command may result in an error if the SELinux configuration still needs adjustment.
