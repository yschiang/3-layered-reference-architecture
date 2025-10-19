# Chapter 4. Security & Policy Enforcement

This chapter defines the core design of security and policy enforcement.  

## 4.1 Architecture Overview
Security and policy enforcement are organized into two layers:

1. **API Gateway (Outer Defense)**  
   - Handles authentication and coarse-grained authorization.  
   - Blocks unauthorized or malformed requests early and records audit events.  
   - Operates on lightweight routing policies (scope, path, method, client type).

2. **Core API (Inner Defense)**  
   - Performs fine-grained authorization and context-aware policy evaluation.  
   - Integrates with PDP for tenant, region, device, and mode (full/semi-auto).  
   - Enforces contextual constraints and optional obligations (MFA, secondary approval, etc.).

### Security Boundary and Trust Relationships
The design follows the **PDP (Policy Decision Point)** and **PEP (Policy Enforcement Point)** separation model, ensuring each request is centrally authenticated, authorized, and audited before business logic is executed.
The following diagram defines the **security boundary** and **trust relationships** among Clients, API Gateway, Core API, and PDP.

```mermaid
flowchart LR
  subgraph EXTERNAL["External Boundary"]
    client["Clients (Automation / Portal)"]
    idp["Corporate SSO (IdP)"]
  end

  subgraph GATEWAY["API Gateway (APIGW) – PEP #1"]
    gw["AuthN + Coarse AuthZ"]
  end

  subgraph INTERNAL["MS System Boundary"]
    core["Core API – PEP #2 (Fine AuthZ + PDP Integration)"]
    pdp["Authorization Service (PDP)"]
    audit["Audit / Observability Stores (Shared)"]
  end

  client --> |Bearer Token| gw
  gw --> |Headers / Security Context| core
  core --> |AuthZ Request| pdp
  gw --> audit
  core --> audit
  core --> pdp
  pdp --> audit
  gw --> |mTLS| core

  style EXTERNAL fill:#fff3e0,stroke:#e69500,stroke-width:2px
  style INTERNAL fill:#e8f5e9,stroke:#43a047,stroke-width:2px
  style GATEWAY fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

---

## 4.2 Security Requirements

### 4.2.1 Policy Requirements
| Control | Status | Description |
|---|---|---|
| **AuthN (Authentication)** | ✅ Required | Verify API Key or JWT at Gateway before processing. |
| **AuthZ (Authorization)** | ✅ Required | Perform fine-grained authorization in Core API using PDP; consider user group, device group, tenant, and context. |
| **Obligations (from PDP)** | ⚙️ Optional | PDP may return obligations such as field visibility, rate limit, or secondary approval. |
| **Audit Trail** | ✅ Required | Gateway and Core record all authorization results and rejections (txId, userId, resource, policyVersion). |

---

### 4.2.2 Known Limitations
| Limitation | Description |
|---|---|
| **Token Refresh / Revocation** | Not implemented. Use short-lived tokens (≤ 5 min) with claim versioning. |
| **Offline PDP Decision Cache** | Optional; local cache TTL ≤ 60 s if PDP unavailable. |

---

### 4.2.3 Implementation Specification
> Defines specific technical requirements and ownership for each control.  
> See **Section 4.5 Implementation Considerations** for discussion on trade-offs.

#### 🔐 Token & Session Handling
| ID | Control | Owner | Strictly Required | Complexity | Notes |
|---|---|---|---|---|---|
| **TS-01** | Validate client JWT (signature, issuer, audience, expiry) | **APIGW** | ✅ Yes | Low | Standard OIDC validation using IdP JWKs |
| **TS-02** | Gateway-issued IST (≤120 s) for Core API | **APIGW + Core** | ⚙️ No | Medium | Optional; see **4.5.1** |
| **TS-03** | Short TTL (≤5 min) + claimVersion | **Client + APIGW** | ✅ Yes | Low | Compensating control for no revocation |
| **TS-04** | Propagate headers (`x-tx-id`, `x-user-id`, `x-tenant-id`, etc.) | **APIGW** | ✅ Yes | Low | Security context added by Gateway |
| **TS-05** | Core validates audience/issuer on passthrough token | **Core API** | ✅ Yes | Low | Mandatory if **TS-02** not used |

#### 🧩 Authorization Context
| ID | Control | Owner | Strictly Required | Complexity | Notes |
|---|---|---|---|---|---|
| **AU-01** | Core → PDP `/authorize` request | **Core API + PDP** | ✅ Yes | Medium | Centralized decision source |
| **AU-02** | Decision cache TTL 15–30s | **Core API** | ⚙️ No | Medium | Optional; see **4.5.2** |
| **AU-03** | Enforce obligations (field visibility, limits) | **Core API** | ✅ Yes | Medium | From PDP result |
| **AU-04** | Cache invalidation via policyVersion | **PDP + Core** | ⚙️ No | Medium | Only with AU-02 |
| **AU-05** | RLS query filters (tenant/region/deviceGroup) | **Core API** | ⚙️ No | Medium | Enable only if required |

#### 📜 Audit & Observability
| ID | Control | Owner | Strictly Required | Complexity | Notes |
|---|---|---|---|---|---|
| **AO-01** | Gateway logs denials (401/403) | **APIGW** | ✅ Yes | Low | Edge attempt audit |
| **AO-02** | Core logs authorization results | **Core API** | ✅ Yes | Low | Includes policyVersion |
| **AO-03** | Append-only audit store | **Shared Service** | ✅ Yes | Medium | Tamper-evident structure |
| **AO-04** | E2E trace correlation (`txId`) | **APIGW + Core** | ✅ Yes | Low | Shared span metadata |
| **AO-05** | Metrics (`latency`, `error_rate`, etc.) | **APIGW + Core** | ✅ Yes | Low | Basis for SLOs |

#### 🔒 Data Protection
| ID | Control | Owner | Strictly Required | Complexity | Notes |
|---|---|---|---|---|---|
| **DP-01** | mTLS between Gateway ↔ Core ↔ Domain | **APIGW + Core** | ✅ Yes | Medium | CN/OU pinning recommended |
| **DP-02** | Header integrity (Gateway-only headers trusted) | **Core API** | ✅ Yes | Low | Strip untrusted headers |
| **DP-03** | Least-privilege claim propagation | **Core API** | ✅ Yes | Low | Minimize identity exposure |
| **DP-04** | Confidential filtering / redaction | **Core API + PDP** | ✅ Yes | Medium | Enforce via obligations |

---

## 4.3 Policy Decision and Enforcement Model
| Role | Description | Implementation |
|---|---|---|
| **PEP (Policy Enforcement Point)** | Gateway and Core enforce authorization. | APISIX / Core Middleware |
| **PDP (Policy Decision Point)** | Evaluates policies, returns allow/deny and obligations. | OPA / Casbin / Cedar |
| **PIP (Policy Information Point)** | Provides user, device, region attributes. | DB / LDAP / Registry |
| **PAP (Policy Administration Point)** | Manages and versions policies. | GitOps / Policy Store |

---

This section explains the **end-to-end security flow** from **Client → Gateway → Core API → PDP → Audit**, and defines the responsibility, implementation, and audit output for each component within the MS security boundary.

## 4.4 Request Flow and Responsibilities
### 4.4.1 Overall Flow

```mermaid
flowchart LR
  subgraph CLIENT["Client"]
    app["Automation App (Full-auto)"]
    ui["User App (Semi-auto Portal)"]
  end

  subgraph GATEWAY["API Gateway (APIGW)"]
    gw["① OBS.start<br>② SEC.authn<br>③ SEC.coarse_authz<br>④ CFG.route_policy<br>⑤ Forward → Core"]
  end

  subgraph CORE["Core API (PEP-app / Facade)"]
    core["⑥ Verify IST<br>⑦ SEC.fine_authz<br>⑧ CFG.resolve (PDP Decision)<br>⑨ Use Case Execution<br>⑩ AUD.write / OBS.end"]
  end

  subgraph PDP["Authorization Service"]
    pdp["Policy Decision Point (RBAC / ABAC / Context)"]
  end

  subgraph AUDIT["Audit & Observability"]
    audit["Audit Logs"]
    obs["Metrics / Traces / Logs"]
  end

  app --> |Bearer Token| gw
  ui --> |Bearer Token| gw
  gw --> |IST + Headers| core
  core --> |AuthZ Request| pdp
  pdp --> |Allow/Deny + Obligations| core
  gw --> audit
  core --> audit
  gw --> obs
  core --> obs
```

**Flow Explanation**

1. **Client** obtains a short-lived token (machine-to-machine or user login) from the corporate SSO.  
2. **API Gateway** validates authentication, applies coarse-grained authorization, and injects observability context.  
3. **Core API** performs fine-grained authorization by querying the PDP.  
4. **PDP** evaluates the policy and returns an allow/deny decision with any obligations.  
5. **Audit and Observability** record every major event with `txId`, `policyVersion`, latency, and result.  

### 4.4.2 Component Responsibilities

| Component | Responsibility | Implementation | Audit Output | Notes |
|------------|----------------|----------------|---------------|--------|
| **Client** | Obtain **Access Token** (Full-auto: Client Credentials; Semi-auto: User Login) and send Authorization header. | OIDC / API Key | – | Full-auto = machine-to-machine; Semi-auto = interactive user with MFA. |
| **API Gateway** | Validate JWT (**signature**, `exp`, `aud`, `iss`); apply **route/scope/method authorization**; issue **IST** for Core. | APISIX (`openid-connect` / `jwt-auth`) | Rejection logs (clientId, reason, txId) | Forwards headers: `x-tx-id`, `x-user-id`, `x-tenant-id`, `x-scopes`, `x-mode`. |
| **Core API** | Verify IST; build **PDP authorization request**; enforce decision and apply obligations. | Core AuthZ Middleware + PDP SDK | Decision log (txId, result, policyVersion) | Local PDP cache (TTL ≤ 60 s) for read operations. |
| **PDP** | Evaluate `{subject, action, resource, context}` and return decision + obligations. | OPA / Casbin / Cedar | Policy decision logs | Combines RBAC + ABAC logic; supports claim versioning. |
| **Audit & Observability** | Collect txId, subject, action, resource, result; link trace/span for latency metrics. | ELK / ClickHouse / Grafana / OpenTelemetry | Immutable append-only records | Unified correlation via `txId`. |

### 4.4.3 Header and Context Example

| Source | Header / Payload | Description |
|---------|------------------|-------------|
| **Client → Gateway** | `Authorization: Bearer <AccessToken>` | OIDC Access Token issued by corporate SSO (IdP). |
| **Gateway → Core API** | `Authorization: Bearer <IST>` | Short-lived internal token issued by Gateway (≤ 120 s TTL). |
| **Gateway → Core API** | `x-user-id`, `x-tenant-id`, `x-device-group`, `x-mode`, `x-scopes`, `x-tx-id` | Propagated security and context headers. |
| **Core → PDP** | JSON body example:<br>`{"subject":{"id":"u123","groups":["pe"],"tenant":"fab_TN"},"action":"tool.update_recipe","resource":{"type":"tool","id":"T-991"},"context":{"mode":"full_auto","region":"Z1"}}` | Fine-grained authorization request. |

## 4.5 Implementation Considerations

### 4.5.1 Shared Audit & Observability

The **Audit and Observability Stores** are implemented as a **shared infrastructure service** across API Gateway and Core API.  
Each component writes to its own logical index (e.g., `apigw-*`, `core-*`) within a shared storage cluster to enable:
- Unified search and correlation (`x-tx-id` as trace ID).  
- Consistent schema for `txId`, `policyVersion`, and `decision`.  
- Role-based access isolation.  
- Differential retention policies.  

---

### 4.5.2 Decision Cache (Optional - TS-06)

**Purpose**  
Decision caching reduces PDP load and improves latency but introduces staleness risk. It is optional and should be applied only to low-sensitivity read operations.

**Pros**
- Reduces round-trips to PDP, improving response latency.  
- Shields brief PDP unavailability.  
- Enables scalable PDP deployments.

**Cons**
- Stale or invalid authorization decisions may persist temporarily.  
- Risk of extended privilege due to outdated cache entries.  
- Requires invalidation, telemetry, and incident playbooks.

**Recommended Configuration**

| Setting | Description |
|----------|--------------|
| **TTL (allow)** | 15–30 seconds |
| **TTL (deny)** | 60 seconds (for throttling) |
| **Scope** | Read-only operations |
| **Cache Key** | policyVersion + claimVersion + subjectId + action + resourceFingerprint |
| **Invalidate On** | Policy or user claim updates |
| **Storage** | Local in-memory LRU cache |
| **Fallback** | Fail-closed for writes, fail-soft for reads |

**Posture Profiles**

| Mode | Description | Use Case |
|------|--------------|----------|
| **Strict** | No caching; always call PDP. | High-risk domains. |
| **Balanced** | Cache reads (15s); writes direct. | Default recommendation. |
| **Aggressive** | Cache wide, rely on broadcasts. | Mature systems only. |

**Summary**  
Start with **Strict**, evolve to **Balanced** once PDP scaling is stable. Avoid caching writes or privilege changes. Emit cache metrics (`authz_cache_hit`, `policyVersion_skew`).

---

### 4.5.3 Implementation Discussion: IST vs Alternatives

**Should we keep the Gateway-issued IST (≤120s)?**  
Not mandatory if the Gateway and Core API share a trusted boundary and mTLS is enforced.

**IST Advantages**
- **Audience scoping:** Limits replay impact if tokens leak.  
- **Short TTL:** Reduces replay window.  
- **Claim minimization:** Forwards minimal info to Core.  
- **Gateway assertions:** Embeds txId, client type, and flags.

**IST Costs**
- Requires signing keys & JWKS distribution.  
- Adds latency and configuration complexity.  

**Alternatives**

| Option | Description | Pros | Cons |
|---------|-------------|------|------|
| **A. Pass-through Access Token** | Core validates original client token (iss/aud/exp). | Simplest, no new infra. | Requires strict mTLS & audience alignment. |
| **B. HMAC Gateway Signature** | Gateway signs headers via shared secret (`x-gw-sig`). | Lightweight, fast. | Shared secret management. |
| **C. Token Exchange (RFC 8693)** | Exchange external token for `ms-core` token. | Standards-based, aud isolation. | Higher complexity. |

**Recommendation Matrix**

| Context | Approach | Rationale |
|----------|-----------|------------|
| Same-team trust, strict mTLS | Pass-through token | Minimal moving parts. |
| Need header integrity | Pass-through + HMAC | Cheap and secure. |
| Multi-tenant / zero-trust | IST or Token Exchange | Future-proofing and aud isolation. |

**Summary**  
If Core and Gateway reside in the same trust boundary with strict mTLS and aud validation, IST can be omitted. For defense-in-depth, add a lightweight HMAC signature header.

---

### 4.5.4 Client Authentication Example (TS-01a)

#### Server-side Validation (Python)

```python
# Validate Client Application using x-api-key or Basic Auth
VALID_KEYS = {"app-001": "abc123xyz", "app-002": "def456uvw"}

def validate_client_auth(request):
    api_key = request.headers.get("x-api-key")
    if api_key not in VALID_KEYS.values():
        raise PermissionError("Invalid or missing API key")

    auth_header = request.headers.get("Authorization")
    if auth_header and auth_header.startswith("Basic "):
        import base64
        user, pw = base64.b64decode(auth_header.split(" ")[1]).decode().split(":")
        if VALID_KEYS.get(user) != pw:
            raise PermissionError("Invalid Basic Auth credentials")
    return True
```

#### Client-side Example (JavaScript)

```javascript
import axios from 'axios';

async function callProtectedAPI() {
  const apiKey = 'abc123xyz';
  const token = 'eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...';

  const headers = {
    'Authorization': `Bearer ${token}`,
    'x-api-key': apiKey,
  };

  try {
    const res = await axios.get('https://apigw.company.com/api/v1/resources', { headers });
    console.log('Response:', res.data);
  } catch (err) {
    console.error('Auth failed:', err.response?.status, err.message);
  }
}

callProtectedAPI();
```

### 4.5.5 User Authentication Example (TS-01b)

#### Server-side JWT Validation (Python)

```python
import jwt
from jwt import PyJWKClient
from datetime import datetime, timezone

JWK_URL = "https://sso.company.com/.well-known/jwks.json"
AUDIENCE = "ms-gateway"
ISSUER = "https://sso.company.com"

def validate_user_jwt(token: str):
    jwk_client = PyJWKClient(JWK_URL)
    signing_key = jwk_client.get_signing_key_from_jwt(token)
    payload = jwt.decode(
        token,
        signing_key.key,
        algorithms=["RS256"],
        audience=AUDIENCE,
        issuer=ISSUER
    )
    exp = payload.get("exp")
    if not exp or datetime.fromtimestamp(exp, timezone.utc) < datetime.now(timezone.utc):
        raise PermissionError("Token expired")
    return payload
```

#### Client-side Example (JavaScript)

```javascript
const token = "eyJhbGciOi..."; // obtained from SSO login flow

fetch('https://api.ms.company.com/v1/user/profile', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
}).then(res => {
  if (!res.ok) throw new Error('Unauthorized');
  return res.json();
}).then(data => console.log(data));
