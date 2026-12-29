# Centralized DevSecOps Compliance Pipeline (SOC 2 & ISO 27001)

This repository hosts the mandatory, immutable CI/CD compliance gate workflow for all organization infrastructure repositories.

## Enforced Security Controls:
- **SOC 2 CC7.1 / ISO A.8.25**: Mandatory Gitleaks secret detection before merge.
- **SOC 2 CC7.1 / ISO A.8.28**: Checkov static IaC analysis (Strict blocking on violations).
- **SOC 2 CC7.2 / ISO A.12.4**: 365-day immutable compliance audit evidence archiving.
- **ISO A.8.32**: Automated Terraform linting and syntax validation.
