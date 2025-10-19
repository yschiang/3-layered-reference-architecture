# Chapter 1–3: MS (Management Platform) API-Centric Architecture

## 1. Overall Architecture

### 1.1 Objective

Establish an API-centric, flavor-agnostic architecture for the MS product platform.  
Externally, MS provides a consistent Core API; internally, it routes to the proper domain backend (A / B / C) through adapters.  
The design emphasizes observability, security, policy governance, and auditable operations.

### 1.2 Scope

This architecture covers:

- **API Gateway (APIGW)**
- **Core API (Abstract Layer / Facade)**
- **Domain Services (A / B / C)**
- **Cross-cutting components** including Observability (OBS), Security (SEC), Configuration & Policy (CFG / PDP), and Audit (AUD).

Client applications and users interact with MS via a unified API surface, without needing to understand flavor-specific differences.

### 1.3 Context Diagram

#### Client Types

- **Full-auto** – Application to MS; fully automated with no human validation.  
- **Semi-auto** – User → Application → MS; requires human interaction and verification.

```mermaid
flowchart LR
    subgraph full["Full-auto Client"]
      app["Automation Application (Machine-to-Machine)"]
    end

    subgraph semi["Semi-auto Client"]
      user["Human User"]
      uiApp["User Application (Portal/UI)"]
      user --> uiApp
    end

    subgraph MS["Management Platform"]
      access["Access API (Unified Entry)"]
    end

    app --> access
    uiApp --> access
```

This diagram defines the external boundary of MS — all clients interact via the Access API, ensuring unified authentication, authorization, and auditability.

### 1.4 Design Principles

- API-first and flavor-agnostic abstraction  
- Separation of decision and enforcement (PDP vs PEP)  
- Layered observability and complete auditability  
- Multi-dimensional isolation (tenant, region, group, device)  
- Declarative policy and configuration with versioning  

### 1.5 Design Goals

- Provide a consistent API surface across all device flavors (A/B/C).  
- Reduce client coupling with backend domain logic.  
- Enable policy-driven routing and authorization.  
- Support full end-to-end traceability (txId, audit events).  

---

## 2. System Overview

### 2.1 MS Product Platform

The MS product platform supports multiple device flavors (A/B/C) through independent backend services (A / B / C).  
Externally, it exposes a unified Core API, ensuring consistent operations and governance.

### 2.2 Access Modes

- **Full-auto:** Application → MS (no human intervention)  
- **Semi-auto:** User → Application → MS (requires user authentication & verification)

The PDP evaluates both subject type (service or user) and mode (full_auto or semi_auto) to determine policies, permissions, and obligations.

### 2.3 Key Interfaces

Examples of API endpoints:

| Method | Endpoint | Description |
|--------|-----------|-------------|
| **POST** | `/v1/devices/{deviceId}/runs` | Start a run for a device. |
| **POST** | `/v1/runs/{runId}/data` | Submit or update run data. |
| **GET** | `/v1/capabilities` | Retrieve supported capabilities. |
| **GET** | `/v1/health` | Health check endpoint. |

### 2.4 Core Operations (Flavor-agnostic)

| Operation | Description |
|------------|-------------|
| **upload** | Sync new document from device edge to MS. |
| **edit** | Sync modified document from edge to MS (with versioning & audit). |
| **deploy** | Push document from MS to specific device or group. |
| **compare** | Compare document between edge and MS (by docId). |
| **compareByDevice** | Compare all docs within a device to MS. |
| **list** | List managed documents for a device. |
| **processing pre-check** | Composite check for consistency and completeness before a transaction. |

---

## 3. Architecture Components

### 3.1 Overview

The MS architecture is composed of modular, independent components designed for scalability, observability, and governance.

### 3.2 Component Diagram

```mermaid
graph LR
  %% ===== Clients =====
  subgraph CLIENTS["Clients"]
    app["Automation Application (Full-auto)"]
    portal["User Application (Semi-auto Portal/UI)"]
  end

  %% ===== API Gateway =====
  subgraph GATEWAY["API Gateway (APIGW)"]
    gw["OBS.start → SEC.authn → SEC.coarse_authz → CFG.route_policy → Forward Core API → OBS.end / AUD(reject)"]
  end

  %% ===== External Auth Provider =====
  auth["Auth Provider (OIDC / Keys)"]

  %% ===== MS Boundary =====
  subgraph MS["MS System Boundary"]

    %% ===== Core =====
    subgraph CORE["Core API (Flavor-agnostic façade)"]
      core["SEC.fine_authz (RLS) → CFG.resolve (PDP Decision) → Business Logic → AUD.write → OBS.end"]
    end

    %% ===== Adapter Layer =====
    subgraph ADAPTERS["Adapters"]
      adpA["Adapter to A"]
      adpB["Adapter to B"]
      adpC["Adapter to C"]
    end

    %% ===== Domain Layer =====
    subgraph DOMAINS["Domain Services"]
      msA["A"]
      msB["B"]
      msC["C"]
    end

    %% ===== Data Access Layer =====
    subgraph DATA_ACCESS["Data Access Layer"]
      legacyDAO["Legacy Server → DAO → Persistence"]
      legacyDirect["Legacy Server → Direct Persistence Access"]
      persist["Persistence (DB / File Storage)"]
      legacyDAO --> persist
      legacyDirect --> persist
    end

    %% ===== Shared Services =====
    subgraph SHARED["Shared Services"]
      policy["Policy Store (PDP Rules)"]
      reg["Registry (Device/Group/Region)"]
    end
  end

  %% ===== Observability & Audit (outside shared) =====
  obs["Observability (Metrics / Logs / Traces)"]
  audit["Audit Store (Audit Logs)"]

  %% ===== Flows =====
  app --> gw
  portal --> gw
  gw --> core
  core --> adpA
  core --> adpB
  core --> adpC
  adpA --> msA
  adpB --> msB
  adpC --> msC
  msA --> legacyDAO
  msB --> legacyDAO
  msC --> legacyDirect

  %% ===== Integrations =====
  gw --> auth
  core --> policy
  core --> reg
  gw --> obs
  core --> obs
  gw --> audit
  core --> audit
```

### 3.3 Component Descriptions

#### API Gateway (APIGW)

**Frontline policy enforcement:**

- `OBS.start` – Initiate trace/span; record txId and requests_total.  
- `SEC.authn` – Validate API Key / JWT (client or user identity).  
- `SEC.coarse_authz` – Enforce route-level RBAC (scope, path, method).  
- `CFG.route_policy` – Route by deviceId, flavor, or claims.  
- `OBS.end / AUD(reject)` – Log rejection attempts and metrics.

#### Core API (Abstract Layer / Facade)

**Central orchestration layer:**

- `SEC.fine_authz` – Enforce resource-level authorization (via PDP + RLS).  
- `CFG.resolve` – Apply context-based policies (rate, whitelist, adapter selection).  
- Execute business logic through Adapters (A/B/C).  
- `AUD.write` – Log results (success/failure with decision and summary).  
- `OBS.end` – Record E2E latency and response outcome.

#### Domain Services

- A / B / C handle flavor-specific business logic.  
- Decoupled through adapters; Core API remains flavor-agnostic.

#### Data Access

- Supports both DAO-mediated and legacy direct persistence access patterns.  
- Unified persistence storage (DB/File).

#### Shared Services

- **Policy Store** – Central PDP rules and configuration.  
- **Registry** – Device, group, and region metadata lookup.  
- **Observability** – Metrics and tracing for both gateway and core.  
- **Audit Store** – Unified repository for all security and operational logs.

