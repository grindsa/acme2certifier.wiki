<!-- markdownlint-disable MD013 -->

<!-- wiki-title: CA Handler for AWS Private CA (ACM PCA) handler -->
<!-- wiki-category: CA Handlers -->

# AWS Private CA (ACM PCA) handler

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

## Status

This handler is **experimental**. It has been developed and covered by unit tests against mocked ACM PCA HTTP responses as well as a [LocalStack ACM PCA](https://docs.localstack.cloud/aws/services/acm-pca/), but it has **not** been validated against a real AWS Private CA deployment by the maintainer.

Real-world testers are highly welcome — please report success, failures, and configuration notes via [GitHub Issues](https://github.com/grindsa/acme2certifier/issues/new) or a pull request.

## Overview

This CA handler enrolls and revokes certificates via [AWS Private Certificate Authority](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html) using the ACM PCA HTTPS JSON APIs (`IssueCertificate`, `GetCertificate`, `RevokeCertificate`) signed with [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html).

That means that there is no `boto3` dependency — only `requests` which is already required by acme2certifier.

The enrollment PEM bundle is **leaf + issuing CA + parent chain (including root when returned by ACM PCA)**. `GetCertificate` often only includes the intermediate; the handler always merges `GetCertificateAuthorityCertificate` for the configured issuing CA so subordinate hierarchies return a full chain. To drop the trust anchor afterward, use [`cert_chain_skip_list`](Certificate-chain-rewrite).

## Prerequisites

- An **ACTIVE** AWS Private CA or LocalStack Ultimate stand-in
- Static IAM credentials (access key + secret), or standard `AWS_*` environment variables
- IAM permissions for:
  - `acm-pca:IssueCertificate`
  - `acm-pca:GetCertificate`
  - `acm-pca:GetCertificateAuthorityCertificate`
  - `acm-pca:DescribeCertificateAuthority`
  - `acm-pca:RevokeCertificate` (if revocation is used)

Named AWS CLI profiles, SSO, and IMDS instance roles are **not** supported (use explicit keys / env vars).

## Configuration

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.aws_pca_ca_handler
aws_region: eu-central-1
certificate_authority_arn: arn:aws:acm-pca:eu-central-1:123456789012:certificate-authority/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
signing_algorithm: SHA256WITHRSA
validity_days: 365
# template_arn: arn:aws:acm-pca:::template/EndEntityCertificate/V1
# endpoint_url: http://localhost:4566
# aws_access_key_id: ...
# aws_secret_access_key: ...
# aws_access_key_id_variable: AWS_ACCESS_KEY_ID
# aws_secret_access_key_variable: AWS_SECRET_ACCESS_KEY
# poll_timeout: 60
# poll_interval: 1.0
# request_timeout: 60
# ca_bundle: /path/to/custom-ca.pem
# verify: True
```

| Parameter                                                           | Required | Description                                                                                                      |
| ------------------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| `aws_region`                                                        | yes      | AWS region of the private CA                                                                                     |
| `certificate_authority_arn`                                         | yes      | ARN of the issuing CA                                                                                            |
| `signing_algorithm`                                                 | no       | Default `SHA256WITHRSA`                                                                                          |
| `validity_days`                                                     | no       | End-entity validity in days (default `365`)                                                                      |
| `template_arn`                                                      | no       | Optional ACM PCA certificate template ARN                                                                        |
| `endpoint_url`                                                      | no       | Custom endpoint (LocalStack, VPC endpoint, etc.); `http://` or `https://`                                        |
| `ca_bundle`                                                         | no       | TLS trust for HTTPS endpoints: PEM path, `True` (system trust, default), or `False` (disable verification)       |
| `verify`                                                            | no       | Set `False` to disable TLS certificate verification (default `True`). Prefer `ca_bundle` over disabling verify   |
| `aws_access_key_id` / `aws_secret_access_key` / `aws_session_token` | yes      | Explicit credentials                                                                                             |
| `*_variable`                                                        | no       | Read the matching credential from an environment variable (direct config overwrites env, same as other handlers) |
| `poll_timeout` / `poll_interval`                                    | no       | Wait loop for `GetCertificate` after issue                                                                       |
| `request_timeout`                                                   | no       | HTTP timeout in seconds (default `60`)                                                                           |

Required unless `endpoint_url` is set (LocalStack placeholder keys `test`/`test` are used), or credentials are available via `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_SESSION_TOKEN` after config load.

## Local development / testing

Unit tests mock HTTPS responses — no AWS account and no LocalStack license required:

```bash
pytest test/test_aws_pca_handler.py
```

### LocalStack (Ultimate plan required)

[LocalStack ACM PCA](https://docs.localstack.cloud/aws/services/acm-pca/) is available starting with the **Ultimate** plan (not Hobby/Community). If you have a license:

```bash
export LOCALSTACK_AUTH_TOKEN=...
docker run --rm -p 4566:4566 localstack/localstack
```

Bootstrap a **2-level hierarchy** with the shared script used by CI:

- **openssl ROOT** (`CA:TRUE`) — parent trust anchor
- **ACM PCA SUBORDINATE** (PathLen0) — CSR signed by that openssl root, then imported

LocalStack’s `IssueCertificate` + `SubordinateCACertificate_*` templates omit `basicConstraints` / `keyUsage` on the ICA (openssl `verify` error 24), so the script does not use ACM PCA to sign the subordinate CA certificate.

```bash
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=eu-central-1
eval "$(
  .github/actions/wf_specific/aws_pca_ca_handler/localstack_prep/bootstrap_hierarchy.sh \
    --endpoint-url http://localhost:4566 \
    --region eu-central-1
)"
# AWS_PCA_CA_ARN is the issuing subordinate CA.
```

Script path: [`.github/actions/wf_specific/aws_pca_ca_handler/localstack_prep/bootstrap_hierarchy.sh`](../.github/actions/wf_specific/aws_pca_ca_handler/localstack_prep/bootstrap_hierarchy.sh).

```ini
[CAhandler]
handler_module: acme2certifier.cahandlers.aws_pca_ca_handler
aws_region: eu-central-1
certificate_authority_arn: <AWS_PCA_CA_ARN from bootstrap_hierarchy.sh>
endpoint_url: http://localhost:4566
```

The subordinate must be `ACTIVE` before a2c enrollment. Point `certificate_authority_arn` at that issuing CA so enrollment returns leaf + ICA + root.

### Real AWS (cheap trial)

- First private CA per account/Region: **30-day CA operation trial** (issued certificates are still billed).
- Prefer **short-lived certificate mode** (~$50/month) for experiments.
- Delete the CA after testing to stop the monthly fee.

## ACME profiles / EAB

`template_arn` can be overridden via EAB profiling / ACME profiles using the mapping field `template_arn` (same pattern as other handlers).

## Revocation

Revocation maps ACME/RFC 5280 reason names to AWS `RevocationReason` values (`UNSPECIFIED`, `KEY_COMPROMISE`, …). CRL/OCSP publication depends on the CA’s revocation configuration in AWS.

## Acknowledgements

Enrollment and revocation for this handler were developed and exercised in CI against [LocalStack ACM PCA](https://docs.localstack.cloud/aws/services/acm-pca/) on the Ultimate tier. That access was provided by the [LocalStack for Open Source](https://www.localstack.cloud/localstack-open-source) program.

[![Supported by LocalStack](https://raw.githubusercontent.com/localstack/.github/main/assets/localstack-readme-banner.svg)](https://www.localstack.cloud/localstack-open-source)
