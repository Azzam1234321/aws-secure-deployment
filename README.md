# AWS Secure Container Deployment (DevSecOps CI/CD Pipeline)

An automated, zero-cost DevSecOps pipeline that builds a hardened Python container image, scans it for critical vulnerabilities using **Trivy**, and securely pushes verified artifacts to **Amazon Elastic Container Registry (ECR)** via **GitHub Actions**.

---

## Architecture & Workflow

```text
Developer Push (main)
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│                 GitHub Actions Pipeline                  │
│                                                          │
│  1. Checkout Code                                        │
│  2. Authenticate to AWS (IAM Least-Privilege Secrets)    │
│  3. Build Hardened Alpine Docker Image (~29 MB)          │
│  4. Trivy Security Gate (Fail on CRITICAL CVEs)          │
│  5. Push Verified Image (SHA + latest)                   │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
              ┌─────────────────────────────┐
              │         Amazon ECR          │
              │     devsecops-app-repo      │
              │   (us-east-1 | Scan-on-Push)│
              └─────────────────────────────┘
```

---

## Security Controls Implemented

* **Zero Root Keys (IAM Hygiene):** Deleted AWS Root Account access keys permanently to eliminate high-impact credential exposure.
* **Principle of Least Privilege:** Created a dedicated programmatic IAM user (`github-actions-deployer`) scoped strictly to `AmazonEC2ContainerRegistryPowerUser`, with credentials encrypted in **GitHub Secrets** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).
* **Container Hardening (`Dockerfile`):**
  * Built on a minimal `python:3.11-alpine` base image, patched at build time (`apk update && apk upgrade --no-cache`).
  * Stripped build/package managers (`pip`, `setuptools`, `ensurepip`) to minimize the runtime attack surface and keep the final image size at **29.02 MB**.
  * Enforced **non-root execution** using a dedicated unprivileged user (`appuser`).
* **Shift-Left Vulnerability Scanning:** Integrated **Trivy** as a blocking CI security gate (`exit-code: 1`, `severity: CRITICAL`, `ignore-unfixed: true`) to prevent vulnerable images from reaching the cloud registry.
* **Defense-in-Depth Registry Scanning:** Enabled **Scan on push** on the private Amazon ECR repository (`devsecops-app-repo`) for continuous cloud-side visibility.
* **Immutable & Traceable Tagging:** Every build is tagged with both the exact Git commit SHA (`${{ github.sha }}`) for auditability and `latest`.

---

## Project Structure

```text
aws-secure-deployment/
├── .github/
│   └── workflows/
│       └── deploy-ecr.yml   # CI/CD & Trivy security gate workflow
├── app.py                   # Lightweight Python application (Port 8080)
├── Dockerfile               # Hardened, non-root Alpine container definition
└── README.md                # Project documentation
```

---

## Tech Stack

| Category | Tools & Services |
| :--- | :--- |
| **Cloud Provider** | AWS (Amazon ECR, IAM) — Region: `us-east-1` |
| **CI/CD Automation** | GitHub Actions |
| **Containerization** | Docker (`python:3.11-alpine`) |
| **Security Scanning** | Aqua Trivy, AWS ECR Scan on Push |
| **Application** | Python 3.11 |

---

## Verification & Results

* **Pipeline Execution:** Completed end-to-end build, vulnerability scan, and ECR push in **48 seconds**.
* **Image Footprint:** **29.02 MB** (well within the AWS ECR Free Tier limit of 500 MB/month — **$0.00 cost**).
* **Security Gate:** Passed with **0 CRITICAL** vulnerabilities.

---

## How to Replicate

1. **Create an Amazon ECR Private Repository** named `devsecops-app-repo` in `us-east-1` with **Scan on push** enabled.
2. **Create a Least-Privilege IAM User** with the `AmazonEC2ContainerRegistryPowerUser` policy and generate Access Keys.
3. **Configure GitHub Repository Secrets** under `Settings → Secrets and variables → Actions`:
   * `AWS_ACCESS_KEY_ID`
   * `AWS_SECRET_ACCESS_KEY`
4. **Push to `main`** to trigger the automated build, Trivy scan, and push to ECR.