# ReleaseShield DevSecOps — Architecture

**Author:** Annam Ramu  
**Project:** DevOps Portfolio — Project 02  
**Infrastructure:** AWS EC2 | Amazon Linux 2023

## 1. CI/CD Architecture

```mermaid
flowchart TD

    G["GitHub - Java Application"]

    subgraph AWS["AWS Cloud Infrastructure"]

        subgraph J["EC2 01 - Jenkins Server"]
            C["Git Checkout"]
            M["Maven Build and Test"]
            W["WAR Artifact Verification"]
            U["Nexus Artifact Upload"]
        end

        subgraph S["EC2 02 - SonarQube Server"]
            A["Static Code Analysis"]
            Q{"Quality Gate"}
        end

        subgraph N["EC2 03 - Nexus Server"]
            R["Maven Hosted Repository"]
            V["Versioned WAR Artifacts"]
        end

        subgraph D["EC2 04 - Application Server"]
            SSH["Passwordless SSH"]
            DR["Docker Runtime"]
        end

    end

    G --> C
    C --> M
    M --> W
    W --> A
    A --> Q
    Q -->|Passed| U
    Q -->|Failed| F["Pipeline Aborted"]
    U --> R
    R --> V

    J -->|Verified SSH Connection| SSH
    SSH --> DR

    subgraph NEXT["Planned Container Security Pipeline"]
        B["Docker Image Build"]
        T["Trivy Vulnerability Scan"]
        SG{"Security Gate"}
        H["Docker Hub"]
        DEP["Automated Deployment"]
        ST["Smoke Test and Rollback"]
    end

    U -.-> B
    B -.-> T
    T -.-> SG
    SG -.->|Passed| H
    SG -.->|Failed| F
    H -.-> DEP
    DEP -.-> DR
    DEP -.-> ST

    classDef completed fill:#123524,stroke:#22c55e,color:#ffffff
    classDef pending fill:#252a34,stroke:#94a3b8,color:#ffffff,stroke-dasharray:5 5
    classDef failure fill:#451a1a,stroke:#ef4444,color:#ffffff

    class G,C,M,W,A,Q,U,R,V,SSH,DR completed
    class B,T,SG,H,DEP,ST pending
    class F failure
```

## 2. Infrastructure Components

| Server | Technology | Port | Purpose |
|---|---|---|---|
| Jenkins | Jenkins, Java, Maven, Docker, Trivy | 8080 | Pipeline orchestration |
| SonarQube | SonarQube, PostgreSQL | 9000 | Code quality analysis |
| Nexus | Nexus Repository Manager, H2 | 8081 | Artifact management |
| Application | Docker, SSH | 22, 1111 (planned app port) | Deployment target |

## 3. Network Communication

| Source | Destination | Port |
|---|---|---|
| Jenkins | SonarQube | TCP 9000 |
| SonarQube | Jenkins webhook | TCP 8080 |
| Jenkins | Nexus | TCP 8081 |
| Jenkins | Application server | TCP 22 |
| Jenkins | External registries | TCP 443 |

Internal service communication uses private IP addresses.

Administrative access should be restricted using AWS Security Groups.

## 4. Security Architecture

- Jenkins-managed credentials.
- SonarQube automated Quality Gate.
- Dedicated Nexus deployment account.
- SSH host fingerprint verification.
- Passwordless deployment authentication.
- Persistent Nexus data storage.
- Versioned Maven artifacts.
- Planned Trivy HIGH and CRITICAL vulnerability gate.

## 5. Implementation Status

### Completed

- AWS EC2 infrastructure.
- Jenkins CI orchestration.
- Maven build and testing.
- WAR artifact generation.
- SonarQube analysis and Quality Gate.
- Successful Nexus upload stage.
- SSH and remote Docker connectivity.

### Pending or Unverified

- Independent Nexus artifact verification.
- Nexus administrator recovery.
- Docker image build automation.
- Trivy security enforcement.
- Docker Hub publishing.
- Application deployment.
- Smoke testing and rollback.

## 6. Design Decisions

Dedicated EC2 instances were selected to demonstrate
service isolation, network communication and
distributed CI/CD infrastructure.

This is a learning environment, not a production-ready
architecture. TLS, stronger secret management,
dependency upgrades and automated infrastructure
provisioning are future improvements.

## 7. Related Documentation

- [Project README](../README.md)
- [Jenkins Pipeline](../Jenkinsfile)
- [Troubleshooting](../docs/TROUBLESHOOTING.md)
