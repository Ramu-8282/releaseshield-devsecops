# ReleaseShield DevSecOps — Troubleshooting & Root Cause Analysis

**Author:** Annam Ramu

**Environment:** AWS EC2 | Amazon Linux 2023

## Overview

This document records technical challenges encountered during the implementation of ReleaseShield DevSecOps, including diagnostic approaches, resolutions, validation steps and lessons learned.

---

## Incident 01 — Incorrect Git Branch

**Component:** Git / GitHub

**Status:** Resolved

### Problem

The cloned application repository contained only a README file instead of the expected Maven application.

### Root Cause

The default branch did not contain the application source code. The application was available in the master branch.

### Diagnostic Commands

```bash
git branch -a
git ls-remote --heads origin
ls -la
```

### Resolution

```bash
git checkout master
ls -la
```

Updated the Jenkins checkout stage to explicitly select the master branch.

### Validation

- Maven pom.xml identified.
- Application source files available.
- Dockerfiles identified.
- Maven build completed successfully.

### Lesson Learned

Always verify repository branches and application structure before configuring automated builds.

---

## Incident 02 — Docker Socket Permission Denied

**Component:** Linux / Docker

**Status:** Resolved

### Problem

Non-root users required appropriate permissions to communicate with the Docker daemon.

### Root Cause

Docker daemon access is restricted through Unix socket permissions.

### Diagnostic Commands

```bash
whoami
id
groups
ls -l /var/run/docker.sock
docker ps
```

### Resolution

Configured Docker group membership for the required users on their respective servers.

On the Jenkins server:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

On the application server:

```bash
sudo usermod -aG docker ec2-user
```

Established a new login session to refresh group membership.

### Validation

```bash
sudo -u jenkins docker ps
```

Remote Docker execution was also verified through SSH.

### Security Consideration

Docker group membership provides root-equivalent privileges. This approach was used for the dedicated lab environment and requires stronger isolation in production.

---

## Incident 03 — SSH Authentication and Host Verification

**Component:** SSH / AWS EC2

**Status:** Resolved

### Problem

Jenkins required non-interactive access to the application server for automated deployment.

### Resolution

- Generated a dedicated ED25519 deployment key.
- Configured the application server's authorized_keys file.
- Preserved existing authorized keys.
- Verified the remote SSH host fingerprint.
- Tested passwordless authentication as the Jenkins service user.

### Validation

```bash
sudo -H -u jenkins ssh \
  -o BatchMode=yes \
  -i /var/lib/jenkins/.ssh/releaseshield_deploy \
  ec2-user@APP_PRIVATE_IP \
  'hostname; whoami; docker ps'
```

### Result

Jenkins successfully connected to the application server and executed Docker commands remotely.

### Lesson Learned

SSH authentication, host verification, file permissions and service-user identity must be validated independently before automating remote deployment.

---

## Incident 04 — SonarQube Connectivity and Webhook Configuration

**Component:** SonarQube / Jenkins / AWS Networking

**Status:** Quality Gate passed; independent webhook delivery verification pending.

### Problem

SonarQube connectivity and webhook configuration required investigation during pipeline integration.

### Diagnostic Commands

```bash
curl -I http://SONAR_PRIVATE_IP:9000
curl http://SONAR_PRIVATE_IP:9000/api/system/status
```

### Configuration

- Verified SonarQube service availability.
- Configured SonarQube authentication in Jenkins.
- Configured the Jenkins SonarQube installation.
- Identified the required webhook endpoint.
- Implemented automated Quality Gate enforcement.

Webhook endpoint:

```text
http://JENKINS_PRIVATE_IP:8080/sonarqube-webhook/
```

### Validation

The Jenkins SonarQube analysis and Quality Gate stages completed successfully.

### Lesson Learned

Service availability, authentication, network connectivity and webhook delivery are separate integration requirements.

---

## Incident 05 — Nexus Authentication Failure

**Component:** Nexus Repository Manager

**Status:** Resolved

### Problem

Nexus returned HTTP 401 Unauthorized during repository authentication testing.

### Investigation

- Verified Nexus service availability.
- Reviewed deployment user configuration.
- Reviewed repository permissions.
- Rechecked authentication credentials.

### Resolution

Corrected the deployment account credentials and configured the Jenkins credential entry.

### Validation

```bash
curl -u jenkins \
  -I http://NEXUS_PRIVATE_IP:8081/repository/releaseshield-releases/
```

The command prompts for the password rather than embedding it in shell history.

### Result

Authenticated repository access returned HTTP 200 OK.

### Lesson Learned

HTTP 401 generally indicates an authentication problem, whereas HTTP 403 generally indicates insufficient authorization.

---

## Incident 06 — Jenkins Nexus Artifact Upload Failure

**Component:** Jenkins / Nexus

**Status:** Resolved at pipeline execution level.

### Problem

Jenkins Build #2 failed during the Nexus Artifact Upload stage.

### Investigation

Reviewed pipeline configuration and Nexus integration settings.

### Resolution

Restored the complete declarative pipeline configuration with the appropriate repository, credential reference and artifact path.

### Result

Build #3 completed successfully, including the Nexus Artifact Upload stage.

### Observed Build Results

| Build | Result |
|---|---|
| Build #1 | Successful CI and Quality Gate |
| Build #2 | Nexus stage failed |
| Build #3 | Successful CI and Nexus upload stage |

### Remaining Validation

Independent confirmation of the published artifact through the Nexus repository interface remains pending.

### Lesson Learned

Validate pipeline changes incrementally and retain a known-good pipeline configuration.

The exact root cause of Build #2 was not conclusively established because its full error log was not retained.

---

## Incident 07 — Nexus Administrator Password Recovery

**Component:** Nexus / Docker / H2 Database

**Status:** Recovery pending.

### Problem

Administrator credentials were unavailable, and the initial admin.password file no longer existed.

### Investigation

```bash
docker ps -a
docker exec nexus ls -la /nexus-data
docker inspect nexus --format '{{json .Mounts}}'
docker exec nexus ls -lh /nexus-data/db
```

### Findings

- Nexus was running inside a Docker container.
- Repository data was stored in a persistent Docker volume.
- Nexus used an embedded H2 database.
- The database file was nexus.mv.db.

### Recovery Precautions

- Stopped Nexus before copying database files.
- Created a protected offline database backup.
- Restarted the existing container.
- Preserved the original persistent volume.
- Investigated the embedded H2 console.

### Remaining Issue

The H2 console did not respond during initial connectivity testing. Administrator password recovery has not been confirmed.

The temporary H2 console configuration must be disabled or reverted when recovery is abandoned or completed.

### Lesson Learned

Always establish a backup and recovery strategy before modifying application databases or authentication configurations.

---

## Operational Lessons

1. Verify infrastructure connectivity before integrating services.
2. Test commands using the actual automation service account.
3. Use Jenkins credentials rather than hardcoded passwords.
4. Validate each pipeline stage independently.
5. Preserve persistent data before recovery operations.
6. Record successful and failed builds as engineering evidence.
7. Distinguish verified results from planned functionality.

## Future Improvements

- Enforce container vulnerability scanning with Trivy.
- Implement automated deployment and rollback.
- Introduce infrastructure provisioning with Terraform.
- Implement stronger secret management.
- Replace legacy application dependencies and container base images.
- Improve monitoring and operational observability.

---

*This document records a hands-on learning environment. Unverified results and unresolved incidents are explicitly identified.*
