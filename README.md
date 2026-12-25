# secure-k8s-platform

A secure Kubernetes platform, built in public. It wires together infrastructure as code, a signed software supply chain, admission control and runtime detection the way a production DevSecOps team runs them.

> **Status:** in progress. Each milestone below is ticked off as it lands, with the pull request that delivered it.

## What it demonstrates

| Area | How it's done here |
| --- | --- |
| Infrastructure as code | Terraform for an AWS VPC and EKS cluster, plus a local kind cluster for free testing |
| CI/CD without long-lived keys | GitHub Actions authenticating to AWS through OIDC |
| Shift-left scanning | Checkov on Terraform, Trivy on images and manifests, gitleaks for secrets |
| Software supply chain | SBOMs with Syft, image signing and verification with Cosign |
| Admission control | Kyverno policies: signed images only, no privileged pods, required resource limits |
| Runtime detection | Falco rules with alerts routed to Slack |
| Observability | Prometheus and Grafana dashboards for cluster and policy health |

## Architecture

```mermaid
flowchart LR
  dev[Developer push] --> gha[GitHub Actions]
  gha -->|Checkov, Trivy, gitleaks| gate{Checks pass?}
  gate -->|yes| build[Build image and Syft SBOM]
  build --> sign[Cosign signature]
  sign --> reg[(Container registry)]
  gha -->|OIDC, no stored keys| aws[AWS]
  aws --> eks[EKS cluster]
  reg --> eks
  eks --> kyv[Kyverno: verify signatures, block privileged pods]
  eks --> falco[Falco runtime detection]
  falco --> alerts[Slack alerts]
  eks --> prom[Prometheus and Grafana]
```

## Milestones

- [ ] 1. Local kind cluster, a sample app and baseline Kyverno policies
- [ ] 2. CI pipeline with Checkov, Trivy and gitleaks gates on every pull request
- [ ] 3. Supply chain: Syft SBOMs and Cosign signing, enforced by Kyverno at admission
- [ ] 4. Terraform for an AWS VPC and EKS, deployed from GitHub Actions through OIDC
- [ ] 5. Falco runtime detection with alert routing, plus Prometheus and Grafana dashboards
- [ ] 6. Threat model, runbooks and a short demo video

## Planned layout

```
infra/terraform/      AWS VPC and EKS
clusters/local/       kind config for free local runs
apps/demo/            sample service and Dockerfile
policies/kyverno/     admission policies
detections/falco/     runtime rules
.github/workflows/    CI and deploy pipelines
docs/                 threat model, runbooks, design decisions
```

## Cost

Everything runs on a local kind cluster at no cost. The AWS path is optional, and each demo environment is torn down with `terraform destroy`.

## Author

Simardeep Singh · [LinkedIn](https://www.linkedin.com/in/simardeep-singh-9b24b3217) · Calgary, Canada
