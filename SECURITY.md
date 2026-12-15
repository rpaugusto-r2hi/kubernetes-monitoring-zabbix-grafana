# Security Policy

## Security Principles

This project follows a least-privilege monitoring approach.

Kubernetes API access should be restricted to the read-only permissions required by the monitoring solution.

## Deployment Recommendations

- Use a dedicated Kubernetes Service Account.
- Apply least-privilege RBAC permissions.
- Validate Kubernetes API TLS certificates.
- Protect kubeconfig files.
- Restrict access to Zabbix Agent configuration files.
- Never expose authentication tokens.
- Avoid administrative Kubernetes credentials.
- Review monitoring permissions before production deployment.

## Sensitive Information

Do not commit:

- Kubernetes authentication tokens.
- Private keys.
- Production kubeconfig files.
- Internal infrastructure addresses.
- Customer information.
- Production credentials.
- Sensitive monitoring exports.

## Reporting Vulnerabilities

Please report security issues privately to the repository maintainer.

Do not include credentials or sensitive infrastructure information in public issues.