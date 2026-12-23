TITLE - # 🛡️ ReleaseShield DevSecOps

My hands-on DevSecOps implementation demonstrating automated Java application builds, static code analysis, Quality Gates, artifact management and AWS-based deployment infrastructure.

**Author:** yeah its me - Annam Ramu

**Project:** DevOps Portfolio — Project 02

**Status:** CI and artifact publishing milestone completed; container security and deployment pending.

## 1. Project Objective

Build a production-style CI/CD workflow using AWS EC2, Jenkins, Maven, SonarQube, Nexus, Docker and Trivy while implementing automated quality checks, artifact versioning and secure deployment communication.

## 2. Technology Stack

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| AWS EC2           | Cloud infrastructure            |
| Amazon Linux 2023 | Operating system                |
| Git and GitHub    | Source code management          |
| Jenkins           | Pipeline orchestration          |
| Maven             | Application build and testing   |
| SonarQube         | Static code analysis            |
| Nexus             | Artifact repository             |
| Docker            | Containerization                |
| Trivy             | Planned vulnerability scanning  |
| Docker Hub        | Planned image registry          |
| SSH               | Remote deployment communication |

## 3. Infrastructure Architecture

Four dedicated AWS EC2 instances were configured:

- Jenkins server — CI/CD orchestration and build tools.
- SonarQube server — Static code analysis and Quality Gates.
- Nexus server — Persistent artifact repository.
- Application server — Docker runtime and remote deployment target.

## 4. Pipeline Workflow

GitHub → Jenkins → Maven Build and Test → Artifact Verification → SonarQube Analysis → Quality Gate → Nexus Artifact Upload

Planned extension:

Docker Build → Trivy Scan → Security Gate → Docker Hub → Remote Deployment → Smoke Testing → Rollback

## 5. Implementation Results

- Successfully executed the Jenkins CI pipeline.
- Generated and archived the vprofile-v2.war artifact.
- Artifact size: 46.24 MiB.
- Passed the SonarQube Quality Gate.
- Successfully executed the Nexus artifact upload stage.
- Verified passwordless SSH authentication.
- Verified remote Docker execution.
- Recorded an approximately 50-second pipeline runtime.

## 6. Challenges and Troubleshooting

### Git branch mismatch

The default branch contained only a README file.

Resolution: Inspected remote Git branches and selected the master branch containing the Maven application and Dockerfiles.

### Docker socket permission denied

The remote deployment user could authenticate through SSH but could not execute Docker commands.

Resolution: Configured Docker group membership and verified access through a new SSH session.

### SSH authentication and host verification

Configured a dedicated ED25519 deployment key, preserved the existing authorized keys and verified the remote host fingerprint.

### SonarQube webhook integration

Identified missing webhook configuration and investigated the communication requirements between SonarQube and Jenkins.

The Quality Gate subsequently passed. Independent webhook delivery verification remains pending.

### Jenkins pipeline execution failure

An intermediate build failed when the Nexus stage was introduced.

Resolution: Restored the complete declarative pipeline structure and executed a successful subsequent build.

### Nexus administrator access

Identified the persistent Docker volume and embedded H2 database after losing administrator access.

Created an offline database backup before attempting recovery. Administrator recovery remains unresolved.

## 7. Security Considerations

- Dedicated Jenkins deployment credentials.
- Private IP communication between AWS services.
- SSH host fingerprint verification.
- Automated SonarQube Quality Gate.
- Build-specific Nexus artifact versions.
- Restricted Security Group access.
- Planned removal of hardcoded database secrets.
- Planned HIGH and CRITICAL vulnerability enforcement using Trivy.

Docker group membership grants elevated privileges and is accepted only for this dedicated learning environment.

## 8. Implementation Roadmap

- [x] AWS infrastructure configuration
- [x] Jenkins installation and configuration
- [x] Maven build and testing
- [x] SonarQube analysis
- [x] Quality Gate enforcement
- [x] Nexus artifact upload stage
- [x] Passwordless SSH
- [x] Remote Docker access
- [ ] Independent Nexus artifact verification
- [ ] Nexus administrator recovery
- [ ] Docker image automation
- [ ] Trivy vulnerability scanning
- [ ] Docker Hub image publishing
- [ ] Automated application deployment
- [ ] Smoke testing and rollback
- [ ] Infrastructure automation with Terraform

## 9. Key Learnings

This project strengthened my understanding of CI/CD orchestration, Linux administration, AWS networking, application build automation, artifact management, SSH authentication and systematic troubleshooting.

## 10. Application Source Attribution

The Java Maven application used for this implementation originates from:

[https://github.com/devops0014/dockerwebapp](https://github.com/devops0014/dockerwebapp)

My contribution focuses on infrastructure configuration, pipeline implementation, integration, troubleshooting and security improvements.

## 11. Disclaimer

This is a hands-on learning and portfolio project. Production readiness has not been established. Legacy application dependencies, container vulnerabilities, credential management and deployment reliability require further validation.

## Project Documentation

- [Jenkins Pipeline](Jenkinsfile)
- [Troubleshooting and Root Cause Analysis](docs/TROUBLESHOOTING.md)

## Architecture Diagram

Explore the complete infrastructure design, CI/CD
workflow, network communication and security gates.

[View ReleaseShield Architecture](architecture/ARCHITECTURE.md)
