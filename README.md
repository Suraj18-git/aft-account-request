# AFT – Account Request Repository

## Overview
This repository is used to **request and manage new AWS account creation** using **AWS Account Factory for Terraform (AFT)** integrated with **AWS Control Tower**.

Each commit to this repository represents a **new or updated account request**, which is automatically processed by the AFT pipeline.

## Purpose
- Request new AWS accounts in a controlled and automated manner
- Standardize account creation across environments
- Ensure governance, security, and compliance from day one
- Maintain account requests as code (GitOps approach)

## What This Repository Manages
- New AWS account requests
- Account metadata such as:
  - Account name
  - Email address
  - Organizational Unit (OU)
  - Environment (dev / test / prod)
  - Account tags
- Input variables required by AFT for account provisioning

## How Account Creation Works
1. A new account request file is added or updated in this repository
2. The change is committed and pushed to GitHub
3. AFT pipeline detects the update
4. AFT triggers AWS Control Tower Account Factory
5. A new AWS account is created and enrolled
6. Post-creation customizations are applied automatically

## Repository Structure
