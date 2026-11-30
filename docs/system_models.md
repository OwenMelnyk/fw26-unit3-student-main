# Unit 3 Architectural & Fundamental System Models (CDK5 Chapter 2)

**Group Members:** `<List Group Members>`  
**Assigned Track:** `<Track 1 / Track 2 / Track 3 / Track 4>`  

---

## 1. Architectural Model (CDK5 Section 2.3)

### 1.1 System Architecture Diagram
> **[GROUP TODO]:** Insert your custom architectural diagram/illustration here (Mermaid diagram, SVG/PNG image in `docs/images/`, or ASCII architecture blueprint) showing:
> - Communicating entities (`robot-a0`..`robot-a3`, Telemetry State Bus, E-CARGO GRA Solver, Kubernetes API Server / `etcd`)
> - Indirect communication (asynchronous telemetry snapshots) vs. direct request-reply RPC (`PATCH` pod metadata)
> - Logical/physical placement across simulated edge agents and centralized Kubernetes control plane

```mermaid
flowchart TD
    %% Replace or expand this starter diagram with your detailed architectural model
    A0[Robot Pod a0] -->|Telemetry| BUS[Telemetry & State Bus]
    A1[Robot Pod a1] -->|Telemetry| BUS
    A2[Robot Pod a2] -->|Telemetry| BUS
    A3[Robot Pod a3] -->|Telemetry| BUS
    BUS -->|Q Matrix & L Bounds| SOLVER[E-CARGO GRA ILP Solver]
    SOLVER -->|Optimal Matrix X| ORCH[Swarm Orchestrator]
    ORCH -->|RPC PATCH ecargo.role| K8S[Kubernetes API Server]
```

### 1.2 Architectural Analysis
> **[GROUP TODO]:** Provide your analysis covering:
> 1. **Communicating Entities:** Roles and responsibilities of each component.
> 2. **Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.
> 3. **Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.

---

## 2. Fundamental Models (CDK5 Section 2.4)

### 2.1 Interaction Model
> **[GROUP TODO]:** Add a sequence/timing diagram and analyze:
> - Synchronous vs. asynchronous communication assumptions in your control loop
> - Network latency bounds between edge robots and the Kubernetes control plane
> - How clock drift/skew affects telemetry freshness and global state snapshots

### 2.2 Failure Model
> **[GROUP TODO]:** Add a fault-propagation and recovery diagram and analyze:
> - Exact failure/degradation mode modeled in your assigned track (omission, partial hardware fault, energy exhaustion, or QoS overload)
> - Contrast **crash-stop failures** (Unit 2 reactive pod deletion) against **graceful role reconfiguration** (Unit 3 preemptive E-CARGO handoff)

### 2.3 Security Model
> **[GROUP TODO]:** Add a trust-boundary and threat-model diagram and analyze:
> - Trust boundaries between field robot pods and the Kubernetes control plane
> - Potential threats (e.g., spoofed telemetry falsifying `Q[i,j]`, unauthorized pod label `PATCH` operations, wireless link tampering)
> - Concrete security defenses (Kubernetes RBAC least-privilege `ServiceAccount`, mTLS API authentication, cryptographic payload signing)


```mermaid
flowchart TD
    subgraph EDGE["Simulated Edge Robot Environment"]
        A0["robot-a0"]
        A1["robot-a1"]
        A2["robot-a2"]
        A3["robot-a3"]
        BUS["Telemetry State Bus"]

        A0 -->|"Telemetry: Battery 12%"| BUS
        A1 -->|"Telemetry"| BUS
        A2 -->|"Telemetry"| BUS
        A3 -->|"Telemetry"| BUS
    end

    subgraph SECURITY["Security Boundary"]
        SIGN["Payload Signing"]
        TLS["Mutual TLS"]
        RBAC["Kubernetes RBAC / ServiceAccount"]
    end

    subgraph CONTROL["Centralized Kubernetes Control Plane"]
        SOLVER["E-CARGO GRA ILP Solver"]
        ORCH["Swarm Orchestrator"]
        API["Kubernetes API Server"]
        ETCD[("etcd")]

        SOLVER -->|"Assignment Matrix X"| ORCH
        ORCH -->|"PATCH ecargo.role"| API
        API --> ETCD
    end

    BUS -->|"Telemetry / Q Matrix"| SIGN
    SIGN --> TLS
    TLS --> SOLVER

    ORCH --> RBAC
    RBAC -->|"Authorized PATCH"| API

    API -.->|"Updated Role"| A0
    API -.->|"Updated Role"| A1
    API -.->|"Updated Role"| A2
    API -.->|"Updated Role"| A3

    T1["Spoofed Telemetry"]
    T2["Unauthorized PATCH"]
    T3["Wireless Data Tampering"]

    T1 -.-> BUS
    T2 -.-> API
    T3 -.-> TLS

    style EDGE fill:#dbeafe,stroke:#2563eb,color:#000
    style SECURITY fill:#fef3c7,stroke:#d97706,color:#000
    style CONTROL fill:#dcfce7,stroke:#16a34a,color:#000
    style T1 fill:#fee2e2,stroke:#dc2626,color:#000
    style T2 fill:#fee2e2,stroke:#dc2626,color:#000
    style T3 fill:#fee2e2,stroke:#dc2626,color:#000
```
---

> - 2.3.1 Trust boundaries:
> - The E-CARGO system contains two main security environments: the field robot pods and the centralized Kubernetes control plane.

> - The field robot environment consists of four robot agents (robot-a0 through robot-a3) that generate telemetry information, including battery levels, LiDAR status, distance, signal strength, and payload capacity. This information is sent to the Telemetry State Bus and used by the E-CARGO GRA Solver.

> - The centralized Kubernetes control plane contains the solver, Swarm Orchestrator, Kubernetes API Server, and etcd. The orchestrator communicates with the API Server using PATCH requests to update the ecargo.role labels assigned to each robot.

> - A trust boundary exists between these environments because the telemetry information and role reassignment requests must be protected from unauthorized access or modification.

---

> - 2.3.2 Potential Security Threats:
> - Three potential security threats could affect our system:
> 
> - 1. Spoofed Telemetry: An attacker could send false telemetry information to the Telemetry State Bus, causing the E-CARGO solver to calculate incorrect qualification scores in the Q[i,j] matrix. For example, falsely reporting a robot's battery level below 20% could cause it to be incorrectly assigned to the charging role.

> - 2. Unauthorized PATCH Operations: An unauthorized user or component could attempt to modify the ecargo.role labels through Kubernetes PATCH requests. This could result in robots receiving incorrect responsibilities and disrupting the role distribution.

> - 3. Wireless Link Tampering: Telemetry information transmitted between robots and the centralized control plane could potentially be intercepted or modified. This could result in inaccurate information reaching the solver and affecting its assignment decisions.

---

> - 2.3.3 Concrete Security Defence:
> - The following security mechanisms could help protect our distributed system:
>   
> - 1. Kubernetes RBAC and Least-Privilege ServiceAccounts: Kubernetes Role-Based Access Control restricts which components can access or modify resources. The Swarm Orchestrator should use a dedicated ServiceAccount with permission to modify only the required robot pod metadata. Individual robot pods should not have permission to change their own or other robots' roles.
>   
> - 2. Mutual TLS (mTLS) Authentication: Mutual TLS authenticates both communicating components and encrypts information during transmission. This would help protect telemetry information travelling between the field robots and centralized control plane.
>   
> - 3. Cryptographic Payload Signing: Robot telemetry messages could be digitally signed before transmission. The receiving component would verify the signature to ensure the information originated from a trusted robot and was not modified. Timestamps or sequence numbers could also help prevent replayed messages.

---

> - 2.3.4 Security Analysis:
> - The E-CARGO system depends on accurate telemetry information and secure communication between distributed robot agents and the centralized Kubernetes control plane. Spoofed telemetry could affect the qualification matrix and cause incorrect robot assignments, while unauthorized PATCH requests could change robot responsibilities without permission. Wireless communication tampering could also compromise the information used by the solver. Implementing Kubernetes RBAC, mutual TLS authentication, and cryptographic payload signing would help reduce these risks by restricting access, securing communication, and verifying telemetry authenticity. These protections would improve the reliability and security of the distributed architecture.
