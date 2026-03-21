# 🚀 ProxIQ: System Design & Specification
**Ecosystem:** Climon (2026)  
**Type:** Layer 7 Load Balancer & Traffic Orchestrator  
**Language:** Go (Golang)  

---

### 1. Problem Statement
Modern DevOps environments struggle with two extremes in traffic management:
1. **Over-Engineering:** Tools like Nginx or HAProxy require complex DSL (Domain Specific Languages) and external scripts to handle modern deployment patterns (Blue-Green/Canary).
2. **Configuration Fragility:** Standard load balancers often fail silently or crash upon receiving malformed configurations. There is no "pre-flight" validation integrated into the developer workflow.
3. **Inconsistency:** Most CLI tools lack a unified output and configuration standard, making automation across CI/CD pipelines unpredictable.

---

### 2. The Solution: ProxIQ
**ProxIQ** is a high-performance, Go-based Load Balancer designed specifically by the Climon ecosystem. It treats **Infrastructure as Code (IaC)** by using JSON-schema-validated configurations and provides a dedicated management CLI (`piq`) that follows strict industry output standards (COS/CCS).

---

### 3. Architecture Overview

#### 3.1 Traffic Flow Diagram
```mermaid
graph TD
    A[Client Request] --> B{ProxIQ Entry}
    B --> C[SSL/TLS Termination]
    C --> D[Request Middleware]
    D --> E{Strategy Engine}
    E -->|Round Robin/Weighted| F[Backend A]
    E -->|Canary/Shadow| G[Backend B]
    H[Health Monitor] -.->|Updates| E
```

#### 3.2 The Traffic Journey (Step-by-Step)
1.  **Entry:** The request hits the ProxIQ listener on the configured port.
2.  **SSL/TLS:** If configured, certificates are applied (Manual or ACME).
3.  **Validation:** Request headers are checked against defined middleware rules.
4.  **Selection:** The **Strategy Engine** picks a healthy backend based on the active deployment strategy (RR, Canary, A/B, etc.).
5.  **Proxying:** ProxIQ forwards the request, manages the response streaming, and records metrics.

---

### 4. Core Features (The Basics)
*   **L7 Reverse Proxy:** High-concurrency handling using Go's `httputil.ReverseProxy`.
*   **CCS Compliance:** Automatic discovery of `.climon.yaml` and global configs.
*   **Health Monitoring:** Passive and active health checks to ensure zero-downtime routing.
*   **Safe-Start Validation:** Deep semantic check of `config.json` against `attributes.json` before binding to ports.

---

### 5. Advanced Features (The "Wow" Factor)

#### 5.1 Industry-Grade Security
*   **Manual Mode:** Custom paths to `.crt` and `.key` files.
*   **Automatic Mode (ACME):** Zero-touch certificate management via Let's Encrypt (using `certmagic`).

#### 5.2 Next-Gen Deployment Strategies
*   **Blue-Green:** Instant 100% traffic flips between environment groups.
*   **Canary Rollouts:** Incremental weight-based shifts (e.g., 5% -> 25% -> 100%).
*   **A/B Testing:** Header/Cookie-based routing (e.g., send `beta` users to new versions).
*   **Shadowing (Mirroring):** Dual-casting live traffic to test clusters with zero user impact.
*   **Rolling Updates:** Sequential backend updates with health-threshold enforcement.

#### 5.3 The Observability Edge: `piq dashboard`
A real-time **Terminal UI (TUI)** built with `bubbletea` that provides:
*   Visual health indicators (UP/DOWN) for all backends.
*   Spark-line graphs for Requests Per Second (RPS) and Latency.
*   A live stream of actionable P-S-A error logs.

---

### 6. Implementation Roadmap (Phased Approach)

#### Phase 1: The Foundation (Basic)
- [ ] Implement `httputil.ReverseProxy` core.
- [ ] Build the `Strategy` interface and Round-Robin logic.
- [ ] Integrate basic CCS config loading.

#### Phase 2: Intelligence & Safety
- [ ] Implement active health-check goroutines.
- [ ] Build the `piq check` command for schema validation.
- [ ] Add basic P-S-A error formatting.

#### Phase 3: Traffic Orchestration (Advanced)
- [ ] Implement weight-based Canary logic.
- [ ] Add Blue-Green environment switching.
- [ ] Integrate Manual/ACME SSL support.

#### Phase 4: Full Observability
- [ ] Develop the `piq dashboard` TUI.
- [ ] Implement Shadowing/Mirroring logic.
- [ ] Finalize COS-compliant JSON output mode.

---

### 7. P-S-A Error Pattern Examples
*   **Problem:** `Failed to route request.`
*   **Source:** `Backend group 'v2' has 0 healthy nodes.`
*   **Action:** `Check backend health status with 'piq status' or increase health-check timeout in config.json.`

---

### 8. Technical Specification
*   **Runtime:** Go 1.22+
*   **CLI Framework:** Cobra + Viper
*   **Observability:** BubbleTea (TUI)
*   **Security:** CertMagic (ACME)
*   **Format:** Pure JSON/YAML for configs, COS-compliant output for CLI.

---

**Note:** This is an internal design document for ProxIQ. \
*Climon Ecosystem 2026*
