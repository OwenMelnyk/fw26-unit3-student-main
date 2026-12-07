# Unit 3 Architectural & Fundamental System Models (CDK5 Chapter 2)

**Group Members:** Spencer.B, Owen.M, Martin.A, Will.V  
**Assigned Track:** Track 1

---

## 1. Architectural Model (CDK5 Section 2.3)

### 1.1 System Architecture Diagram
> **[GROUP TODO]:** Insert your custom architectural diagram/illustration here (Mermaid diagram, SVG/PNG image in `docs/images/`, or ASCII architecture blueprint) showing:
> - Communicating entities (`robot-a0`..`robot-a3`, Telemetry State Bus, E-CARGO GRA Solver, Kubernetes API Server / `etcd`)
> - Indirect communication (asynchronous telemetry snapshots) vs. direct request-reply RPC (`PATCH` pod metadata)
> - Logical/physical placement across simulated edge agents and centralized Kubernetes control plane

--(COMPLETE)--------------

```mermaid
flowchart TB
    subgraph EDGE["EDGE TIER: Simulated Field Robots (Kubernetes pods)"]
        A0["robot-a0"]
        A1["robot-a1"]
        A2["robot-a2"]
        A3["robot-a3"]
    end

    subgraph CP["CENTRALIZED CONTROL PLANE"]
        BUS["Telemetry State Bus"]
        SCN["Group Scenario<br/>(Q matrix + L bounds)"]
        GRA["E-CARGO GRA Solver"]
        ORC["Swarm Orchestrator"]
        API["Kubernetes API Server"]
        ETCD[("etcd")]
    end

    A0 -. "async telemetry snapshot<br/>(INDIRECT)" .-> BUS
    A1 -.-> BUS
    A2 -.-> BUS
    A3 -.-> BUS

    BUS --> SCN --> GRA --> ORC
    ORC == "PATCH ecargo.role<br/>(DIRECT request-reply RPC)" ==> API
    API == "200 OK" ==> ORC
    API <--> ETCD
    API -. "label updated in place<br/>(no container restart)" .-> EDGE
```

Lines and their meaning:

> 1. Dotted = Indirect, asynchronous: the sender does not wait for a reply 
> 2. Solid = Data passed between components 
> 3. Thick = Direct request-reply RPC to the Kubernetes API 

### 1.2 Architectural Analysis
> **[GROUP TODO]:** Provide your analysis covering:
> 1. **Communicating Entities:** Roles and responsibilities of each component.
> 2. **Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.
> 3. **Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.
 
1.2 Architectural Analysis
--(COMPLETE)--------------

#### 1. Communicating Entities

| Entity | Role and responsibility |
|---|---|
| **Robot pods** (robot-a0 to robot-a3) | Do the field work and report their state (battery, LiDAR, payload, signal, distance) |
| **Telemetry State Bus** | Collects every robot's readings into one snapshot of the swarm |
| **Group Scenario** | Turns the snapshot into scores (Q matrix) and role limits (L_min / L_max) |
| **E-CARGO GRA Solver** | Picks the best role for each robot by maximizing the total score |
| **Swarm Orchestrator** | Tells Kubernetes to change pod labels when a role changes |
| **Kubernetes API Server / etcd** | Stores the official record of which robot has which role |



#### 2. Communication Paradigms

| | Indirect communication (Robots → Telemetry Bus) | Direct RPC (Orchestrator → Kubernetes API) |
|---|---|---|
| **CDK5 paradigm** | Indirect communication (publish-subscribe / state snapshots) | Remote invocation (request-reply) |
| **Waits for reply?** | No (asynchronous) | Yes (waits for 200 OK) |
| **Sender knows receiver?** | No (space decoupled) | Yes |
| **Both online at the same time?** | Not required (time decoupled) | Required |
| **Why it is used** | Robots are on weak wireless links, so sending data should never block them | A role change is a command, so we need confirmation it worked |
| **Track 1 example** | robot-a0 publishes "battery = 12%" | "Set a0 = charging", "Set a3 = lead-scout" |

#### 3. Placement & Reconfiguration Transparency

**Placement**

| Tier | What runs there | Why |
|---|---|---|
| **Edge** | The 4 robot pods | Robots are spread out in the field with no shared memory |
| **Control plane** | Telemetry bus, scenario, solver, orchestrator, Kubernetes API, etcd | The solver needs a view of **all** robots, and robots save battery by not doing the heavy computing |

In our demo, the robots are pods in a Kind cluster, and the control plane is `run_demo.py` plus the Kind control-plane node.

**Reconfiguration transparency**

A robot's role is stored as a **label** (`ecargo.role`) in the pod's metadata, not in its container. Patching a label only updates that metadata, so Kubernetes **does not restart the container**. The robot keeps running and simply gets a new role, and the change is invisible to the running software.

| Robot | Before | After | RESTARTS |
|---|---|---|---|
| robot-a0 | lead-scout | **charging** | 0 |
| robot-a1 | precision-mapper | precision-mapper | 0 |
| robot-a2 | cargo-carrier | cargo-carrier | 0 |
| robot-a3 | standby | **lead-scout** | 0 |


## 2. Fundamental Models (CDK5 Section 2.4)

### 2.1 Interaction Model
> **[GROUP TODO]:** Add a sequence/timing diagram and analyze:
> - Synchronous vs. asynchronous communication assumptions in your control loop
> - Network latency bounds between edge robots and the Kubernetes control plane
> - How clock drift/skew affects telemetry freshness and global state snapshots

The sequence diagram shows how the controller assigns roles in two phases. Phase 1 establishes the baseline. Phase 2 repeats the same steps after `robot-a0`’s battery drops from 95% to 12%.

```mermaid
sequenceDiagram
    participant R as Demo runner
    participant T as Telemetry and scenario
    participant O as Swarm orchestrator
    participant S as GRA solver
    participant K as Kubernetes API

    loop Once per phase
        alt Phase 1 - baseline
            R->>T: Request baseline telemetry
            T-->>R: Snapshot with a0 battery at 95%
        else Phase 2 - battery event
            R->>T: Call inject_scenario_event()
            T-->>R: Snapshot with a0 battery at 12%
        end

        R->>O: Reconcile roles using the snapshot
        O->>T: Calculate qualification scores and role limits
        T-->>O: Return Q, L_min and L_max
        O->>S: Find the best valid assignment
        S-->>O: Return assignment matrix X

        loop Each pod from a0 through a3
            O->>K: GET current pod role
            K-->>O: Return current label
            opt Assigned role differs from current label
                O->>K: PATCH ecargo.role
                K-->>O: Confirm label update
            end
        end

        O-->>R: Reconciliation complete
        opt After Phase 1 only
            R->>R: Wait two seconds
        end
    end

    Note over O,K: In Phase 2, a0 changes to charging first. Later, a3 changes to lead-scout.
```

**Synchronous and asynchronous communication.** In the modelled swarm, robots can send telemetry independently. One robot can report a battery change while another robot’s reading is still in transit. Our demo represents those readings with a snapshot created locally in Python. Once the orchestrator receives the snapshot, its calls are synchronous. It waits for the solver to return an assignment, then waits for each Kubernetes API response before moving on.

**Network delay and handoff timing.** The project specifies no guaranteed maximum time for a reading to reach the controller or for Kubernetes to confirm a label update. The two-second pause is a delay inserted between the two demo phases. During Phase 2, the orchestrator reads all four pod labels and patches two of them. Since it processes `robot-a0` before `robot-a3`, there can be a short interval when `a0` is already labelled `charging` and `a3` is still labelled `standby`.

**Clock drift and telemetry freshness.** Robots’ clocks can run at slightly different rates and gradually disagree about the time. Readings that appear to have been taken together may therefore describe different moments. Network delay can also cause an older 95% reading to arrive after the newer 12% reading. In a deployed system, a sequence number from each robot could identify which of its readings came later. Synchronized clocks and a maximum acceptable reading age could help the controller detect stale data. The demo creates its snapshots locally and does not attach timestamps to the readings.

### 2.2 Failure Model
> **[GROUP TODO]:** Add a fault-propagation and recovery diagram and analyze:
> - Exact failure/degradation mode modeled in your assigned track (omission, partial hardware fault, energy exhaustion, or QoS overload)
> - Contrast **crash-stop failures** (Unit 2 reactive pod deletion) against **graceful role reconfiguration** (Unit 3 preemptive E-CARGO handoff)

```mermaid
flowchart TB
    subgraph U3["Unit 3 — Preemptive recovery from battery depletion"]
        BASE["Baseline: robot-a0 is lead-scout at 95% battery<br/>robot-a3 is on standby"]
        FAULT["Simulated energy depletion: robot-a0 drops to 12%<br/>Its pod is still running"]
        RISK["Below the 20% safety cutoff<br/>Keeping robot-a0 on scout duty risks losing scout coverage"]
        SCORE["Scenario recomputes qualification scores<br/>robot-a0 scores 1.0 for charging and 0 for every other role"]
        SOLVE["E-CARGO GRA solver assigns robot-a0 to charging<br/>and selects robot-a3 to fill the required lead-scout role"]
        PATCH0["Kubernetes PATCH updates robot-a0<br/>lead-scout → charging"]
        PATCH3["Kubernetes PATCH updates robot-a3<br/>standby → lead-scout"]
        HANDOFF["Scout coverage is restored after the second patch<br/>The same pods stay running with zero container restarts"]

        BASE --> FAULT --> RISK --> SCORE --> SOLVE --> PATCH0
        PATCH0 -->|"Brief gap in the lead-scout label"| PATCH3
        PATCH3 --> HANDOFF
    end

    subgraph U2["Unit 2 — Reactive recovery from simulated crash-stop"]
        DELETE["Pod deletion simulates a crash-stop failure"]
        LOSS["The deleted replica stops serving<br/>Available capacity drops"]
        REPLACE["The controller detects the missing replica<br/>and creates a replacement pod"]
        RESTORE["Replica capacity recovers when the replacement is ready"]

        DELETE --> LOSS --> REPLACE --> RESTORE
    end

    style FAULT fill:#fee2e2,stroke:#dc2626,color:#000
    style RISK fill:#fef3c7,stroke:#d97706,color:#000
    style HANDOFF fill:#dcfce7,stroke:#16a34a,color:#000
    style DELETE fill:#fee2e2,stroke:#dc2626,color:#000
    style RESTORE fill:#dcfce7,stroke:#16a34a,color:#000
```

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

2.3.1 Trust boundaries:
> - The E-CARGO system contains two main security environments: the field robot pods and the centralized Kubernetes control plane.
>
> - The field robot environment consists of four robot agents (robot-a0 through robot-a3) that generate telemetry information, including battery levels, LiDAR status, distance, signal strength, and payload capacity. This information is sent to the Telemetry State Bus and used by the E-CARGO GRA Solver.
>
> - The centralized Kubernetes control plane contains the solver, Swarm Orchestrator, Kubernetes API Server, and etcd. The orchestrator communicates with the API Server using PATCH requests to update the ecargo.role labels assigned to each robot.
>
> - A trust boundary exists between these environments because the telemetry information and role reassignment requests must be protected from unauthorized access or modification.

---

2.3.2 Potential Security Threats:
> - Three potential security threats could affect our system:
> 
>   1. Spoofed Telemetry: An attacker could send false telemetry information to the Telemetry State Bus, causing the E-CARGO solver to calculate incorrect qualification scores in the Q[i,j] matrix. For example, falsely reporting a robot's battery level below 20% could cause it to be incorrectly assigned to the charging role.
> 
>   2. Unauthorized PATCH Operations: An unauthorized user or component could attempt to modify the ecargo.role labels through Kubernetes PATCH requests. This could result in robots receiving incorrect responsibilities and disrupting the role distribution.
> 
>   3. Wireless Link Tampering: Telemetry information transmitted between robots and the centralized control plane could potentially be intercepted or modified. This could result in inaccurate information reaching the solver and affecting its assignment decisions.

---

2.3.3 Concrete Security Defence:
> - The following security mechanisms could help protect our distributed system:
> 
>   1. Kubernetes RBAC and Least-Privilege ServiceAccounts: Kubernetes Role-Based Access Control restricts which components can access or modify resources. The Swarm Orchestrator should use a dedicated ServiceAccount with permission to modify only the required robot pod metadata. Individual robot pods should not have permission to change their own or other robots' roles.
> 
>   2. Mutual TLS (mTLS) Authentication: Mutual TLS authenticates both communicating components and encrypts information during transmission. This would help protect telemetry information travelling between the field robots and centralized control plane.
> 
>   3. Cryptographic Payload Signing: Robot telemetry messages could be digitally signed before transmission. The receiving component would verify the signature to ensure the information originated from a trusted robot and was not modified. Timestamps or sequence numbers could also help prevent replayed messages.

---

2.3.4 Security Analysis:
> - The E-CARGO system depends on accurate telemetry information and secure communication between distributed robot agents and the centralized Kubernetes control plane. Spoofed telemetry could affect the qualification matrix and cause incorrect robot assignments, while unauthorized PATCH requests could change robot responsibilities without permission. Wireless communication tampering could also compromise the information used by the solver. Implementing Kubernetes RBAC, mutual TLS authentication, and cryptographic payload signing would help reduce these risks by restricting access, securing communication, and verifying telemetry authenticity. These protections would improve the reliability and security of the distributed architecture.
