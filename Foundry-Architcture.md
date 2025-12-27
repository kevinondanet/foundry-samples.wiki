# Azure AI Foundry Agent Security Architecture Diagrams

## Table of Contents
1. [Master Architecture Overview](#1-master-architecture-overview)
2. [Resource Hierarchy & Trust Boundaries](#2-resource-hierarchy--trust-boundaries)
3. [Security Domain Relationship Map](#3-security-domain-relationship-map)
4. [Least Privilege & RBAC Model](#4-least-privilege--rbac-model)
5. [Agent Identity Lifecycle](#5-agent-identity-lifecycle)
6. [Agent Runtime Architecture](#6-agent-runtime-architecture)
7. [Tool Call Control Flow](#7-tool-call-control-flow)
8. [Data Loss Prevention Layers](#8-data-loss-prevention-layers)
9. [Trust Boundary Isolation](#9-trust-boundary-isolation)
10. [RAG Retrieval Hardening](#10-rag-retrieval-hardening)
11. [Memory & State Compartmentalization](#11-memory--state-compartmentalization)
12. [Prompt Security Architecture](#12-prompt-security-architecture)
13. [Safe Output Rendering Pipeline](#13-safe-output-rendering-pipeline)
14. [Human-in-the-Loop Gating](#14-human-in-the-loop-gating)
15. [Policy Enforcement Framework](#15-policy-enforcement-framework)
16. [Monitoring & Governance Stack](#16-monitoring--governance-stack)
17. [Continuous Adversarial Testing](#17-continuous-adversarial-testing)
18. [AI Threat Modeling Framework](#18-ai-threat-modeling-framework)
19. [End-to-End Security Flow](#19-end-to-end-security-flow)
20. [Cross-Domain Security Matrix](#20-cross-domain-security-matrix)

---

## 1. Master Architecture Overview

```mermaid
flowchart TB
    subgraph AZURE_TENANT["Azure Tenant Boundary"]
        subgraph CONTROL_PLANE["Control Plane (Management)"]
            ARM[Azure Resource Manager]
            POLICY[Azure Policy]
            RBAC[Azure RBAC]
            ENTRA[Microsoft Entra ID]
        end
        
        subgraph AI_FOUNDRY["Azure AI Foundry Platform"]
            subgraph FOUNDRY_RESOURCE["AI Foundry Resource / AI Hub"]
                ACCOUNT[Foundry Account]
                CONNECTIONS[Connections & Secrets]
                NETWORKING[Network Configuration]
                COMPUTE[Managed Compute]
            end
            
            subgraph PROJECTS["Project Layer"]
                PROJ1[Project A]
                PROJ2[Project B]
                PROJ3[Project N...]
            end
            
            subgraph AGENT_SERVICE["Azure AI Agent Service"]
                ORCHESTRATOR[Conversation Orchestrator]
                TOOL_EXEC[Tool Executor]
                CONTENT_SAFETY[Content Safety]
                MEMORY_MGR[Memory Manager]
            end
        end
        
        subgraph DATA_PLANE["Data Plane (Resources)"]
            COSMOS[(Cosmos DB)]
            STORAGE[(Azure Storage)]
            SEARCH[(AI Search)]
            KEYVAULT[(Key Vault)]
        end
        
        subgraph SECURITY_SERVICES["Security Services"]
            DEFENDER[Defender for Cloud]
            SENTINEL[Microsoft Sentinel]
            PURVIEW[Microsoft Purview]
            MONITOR[Azure Monitor]
        end
    end
    
    CONTROL_PLANE --> AI_FOUNDRY
    AI_FOUNDRY --> DATA_PLANE
    SECURITY_SERVICES -.->|monitors| AI_FOUNDRY
    SECURITY_SERVICES -.->|monitors| DATA_PLANE
    
    style AZURE_TENANT fill:#e6f3ff,stroke:#0066cc
    style CONTROL_PLANE fill:#fff2e6,stroke:#cc6600
    style AI_FOUNDRY fill:#e6ffe6,stroke:#009900
    style DATA_PLANE fill:#ffe6e6,stroke:#cc0000
    style SECURITY_SERVICES fill:#f0e6ff,stroke:#6600cc
```

---

## 2. Resource Hierarchy & Trust Boundaries

```mermaid
flowchart TB
    subgraph TENANT["Tenant Trust Boundary"]
        subgraph SUB["Subscription"]
            subgraph RG["Resource Group"]
                subgraph FOUNDRY["Azure AI Foundry Resource"]
                    direction TB
                    HUB_CONFIG[Hub Configuration<br/>Network, Security, Connections]
                    
                    subgraph PROJ_A["Project A Trust Boundary"]
                        AGENTS_A[Agents]
                        FILES_A[Files]
                        EVALS_A[Evaluations]
                        THREADS_A[Threads]
                    end
                    
                    subgraph PROJ_B["Project B Trust Boundary"]
                        AGENTS_B[Agents]
                        FILES_B[Files]
                        EVALS_B[Evaluations]
                        THREADS_B[Threads]
                    end
                end
                
                subgraph CUSTOMER_RESOURCES["Customer-Owned Resources"]
                    COSMOS_DB[(Cosmos DB<br/>Thread Storage)]
                    BLOB[(Blob Storage<br/>Files)]
                    AI_SEARCH[(AI Search<br/>Vector Store)]
                    KV[(Key Vault<br/>Secrets)]
                end
            end
        end
    end
    
    FOUNDRY -->|Private Endpoint| CUSTOMER_RESOURCES
    HUB_CONFIG --> PROJ_A
    HUB_CONFIG --> PROJ_B
    
    PROJ_A x--x|Isolated| PROJ_B
    
    style TENANT fill:#f5f5f5,stroke:#333,stroke-width:3px
    style FOUNDRY fill:#e6f3ff,stroke:#0066cc,stroke-width:2px
    style PROJ_A fill:#e6ffe6,stroke:#009900,stroke-dasharray: 5 5
    style PROJ_B fill:#fff2e6,stroke:#cc6600,stroke-dasharray: 5 5
```

---

## 3. Security Domain Relationship Map

```mermaid
flowchart TB
    subgraph IDENTITY_LAYER["Identity & Access Layer"]
        LP[1. Least Privilege]
        AI[6. Agent Identity]
    end
    
    subgraph RUNTIME_LAYER["Runtime & Execution Layer"]
        AR[2. Agent Runtime]
        TC[3. Tool Call Controls]
        HITL[12. Human-in-the-Loop]
    end
    
    subgraph DATA_LAYER["Data Protection Layer"]
        DLP[4. Data Loss Prevention]
        RAG[8. RAG Hardening]
        MEM[9. Memory Compartmentalization]
    end
    
    subgraph CONTENT_LAYER["Content Security Layer"]
        PROMPT[10. Prompt Security]
        OUTPUT[11. Safe Output Rendering]
    end
    
    subgraph GOVERNANCE_LAYER["Governance & Compliance Layer"]
        MON[5. Monitoring + Governance]
        POL[13. Policy Enforcement]
    end
    
    subgraph ISOLATION_LAYER["Isolation Layer"]
        TRUST[7. Trust Boundary Isolation]
    end
    
    subgraph TESTING_LAYER["Security Testing Layer"]
        RED[14. Adversarial Testing]
        THREAT[15. AI Threat Modeling]
    end
    
    LP --> AI
    AI --> AR
    AR --> TC
    TC --> HITL
    
    LP --> DLP
    AR --> MEM
    RAG --> MEM
    
    TC --> PROMPT
    PROMPT --> OUTPUT
    
    TRUST --> AR
    TRUST --> DATA_LAYER
    
    MON --> POL
    POL --> RUNTIME_LAYER
    POL --> DATA_LAYER
    
    RED --> CONTENT_LAYER
    THREAT --> RED
    
    style IDENTITY_LAYER fill:#e6f3ff,stroke:#0066cc
    style RUNTIME_LAYER fill:#e6ffe6,stroke:#009900
    style DATA_LAYER fill:#ffe6e6,stroke:#cc0000
    style CONTENT_LAYER fill:#fff2e6,stroke:#cc6600
    style GOVERNANCE_LAYER fill:#f0e6ff,stroke:#6600cc
    style ISOLATION_LAYER fill:#f5f5f5,stroke:#333
    style TESTING_LAYER fill:#ffe6f0,stroke:#cc0066
```

---

## 4. Least Privilege & RBAC Model

```mermaid
flowchart TB
    subgraph RBAC_HIERARCHY["RBAC Hierarchy"]
        subgraph ADMIN_ROLES["Administrative Roles"]
            OWNER[Azure AI Owner<br/>Full Control + Data]
            ACC_OWNER[Azure AI Account Owner<br/>Full Actions, No Data]
        end
        
        subgraph DEV_ROLES["Developer Roles"]
            PROJ_MGR[Azure AI Project Manager<br/>Create Projects + Data]
            USER[Azure AI User<br/>Reader + Full Data]
        end
        
        subgraph SERVICE_ROLES["Service Roles"]
            CONN_SECRETS[Cognitive Services<br/>User Contributor]
            SEARCH_CONTRIB[Search Index<br/>Data Contributor]
            BLOB_CONTRIB[Storage Blob<br/>Data Contributor]
        end
    end
    
    subgraph PERMISSION_TYPES["Permission Types"]
        subgraph CONTROL["Control Plane"]
            MGMT[Management Operations<br/>Create, Delete, Configure]
        end
        subgraph DATA["Data Plane"]
            DATA_OPS[Data Operations<br/>Read, Write, Execute]
        end
    end
    
    subgraph SCOPE_HIERARCHY["Scope Hierarchy"]
        TENANT_SCOPE[Tenant]
        SUB_SCOPE[Subscription]
        RG_SCOPE[Resource Group]
        HUB_SCOPE[AI Hub / Foundry]
        PROJ_SCOPE[Project]
    end
    
    OWNER --> MGMT
    OWNER --> DATA_OPS
    ACC_OWNER --> MGMT
    ACC_OWNER x--x DATA_OPS
    PROJ_MGR --> DATA_OPS
    USER --> DATA_OPS
    
    TENANT_SCOPE --> SUB_SCOPE --> RG_SCOPE --> HUB_SCOPE --> PROJ_SCOPE
    
    style ADMIN_ROLES fill:#ffe6e6,stroke:#cc0000
    style DEV_ROLES fill:#e6ffe6,stroke:#009900
    style SERVICE_ROLES fill:#e6f3ff,stroke:#0066cc
    style CONTROL fill:#fff2e6,stroke:#cc6600
    style DATA fill:#f0e6ff,stroke:#6600cc
```

```mermaid
flowchart LR
    subgraph LEAST_PRIV_PRINCIPLES["Least Privilege Implementation"]
        direction TB
        
        P1[Separation of Duties<br/>Control vs Data Plane]
        P2[Role-Based Access<br/>Built-in Roles]
        P3[Scope Limitation<br/>Project-Level Isolation]
        P4[Just-In-Time Access<br/>Conditional Access]
        P5[Identity Segregation<br/>Agent vs User Identity]
    end
    
    subgraph CONTROLS["Enforcement Controls"]
        ENTRA_CA[Entra Conditional Access]
        PIM[Privileged Identity Management]
        ACCESS_REVIEWS[Access Reviews]
        ROLE_ASSIGN[Role Assignment Audit]
    end
    
    P1 --> ENTRA_CA
    P2 --> ROLE_ASSIGN
    P4 --> PIM
    P3 --> ACCESS_REVIEWS
    
    style LEAST_PRIV_PRINCIPLES fill:#e6f3ff,stroke:#0066cc
    style CONTROLS fill:#e6ffe6,stroke:#009900
```

---

## 5. Agent Identity Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Development: Create Agent
    
    Development: Development Phase
    Development: Shared Project Identity
    
    Development --> Testing: Configure & Test
    
    Testing: Testing Phase
    Testing: Shared Project Identity
    Testing: Limited Permissions
    
    Testing --> Publishing: Publish Agent
    
    Publishing: Publishing Process
    Publishing: Create Agent Application
    Publishing: Generate Dedicated Identity
    
    Publishing --> Production: Deploy
    
    Production: Production Phase
    Production: Dedicated Service Principal
    Production: Entra Agent ID
    Production: Right-sized Permissions
    
    Production --> Decommission: Retire
    
    Decommission: Decommissioning
    Decommission: Revoke Permissions
    Decommission: Delete Identity
    
    Decommission --> [*]
```

```mermaid
flowchart TB
    subgraph IDENTITY_TYPES["Identity Types in Azure AI Foundry"]
        subgraph USER_IDENTITY["User Identity"]
            HUMAN[Human Users]
            ENTRA_USER[Entra ID User]
        end
        
        subgraph WORKLOAD_IDENTITY["Workload Identity"]
            MANAGED_ID[Managed Identity<br/>System/User Assigned]
            SVC_PRINCIPAL[Service Principal<br/>App Registration]
        end
        
        subgraph AGENT_IDENTITY["Agent Identity (Preview)"]
            ENTRA_AGENT[Entra Agent ID<br/>AI-Specific Identity Type]
            AGENT_APP[Agent Application<br/>Published Agent]
        end
    end
    
    subgraph AUTH_METHODS["Authentication Methods"]
        API_KEY[API Key<br/>Development Only]
        OAUTH[OAuth 2.0<br/>Client Credentials]
        MANAGED_AUTH[Managed Identity<br/>Secretless]
        CERT[Certificate<br/>X.509]
    end
    
    subgraph PERMISSIONS["Permission Assignment"]
        PROJ_PERMS[Project Permissions]
        TOOL_PERMS[Tool Access]
        DATA_PERMS[Data Access]
        SERVICE_PERMS[Service Access]
    end
    
    USER_IDENTITY --> OAUTH
    WORKLOAD_IDENTITY --> MANAGED_AUTH
    WORKLOAD_IDENTITY --> CERT
    AGENT_IDENTITY --> MANAGED_AUTH
    
    ENTRA_AGENT -->|Right-sized| PERMISSIONS
    
    style AGENT_IDENTITY fill:#e6f3ff,stroke:#0066cc,stroke-width:2px
    style USER_IDENTITY fill:#e6ffe6,stroke:#009900
    style WORKLOAD_IDENTITY fill:#fff2e6,stroke:#cc6600
```

---

## 6. Agent Runtime Architecture

```mermaid
flowchart TB
    subgraph CLIENT["Client Layer"]
        SDK[Python/C# SDK]
        REST[REST API]
        PORTAL[Foundry Portal]
    end
    
    subgraph AGENT_SERVICE["Azure AI Agent Service"]
        subgraph ORCHESTRATION["Orchestration Layer"]
            CONV_MGR[Conversation Manager]
            THREAD_MGR[Thread Manager]
            RUN_ENGINE[Run Engine]
        end
        
        subgraph EXECUTION["Execution Layer"]
            subgraph MANAGED_COMPUTE["Managed Container Compute"]
                CONTAINER1[Agent Container 1]
                CONTAINER2[Agent Container 2]
                CONTAINER_N[Agent Container N]
            end
            TOOL_ROUTER[Tool Router]
            MODEL_ROUTER[Model Router]
        end
        
        subgraph SAFETY["Safety Layer"]
            INPUT_FILTER[Input Filter]
            OUTPUT_FILTER[Output Filter]
            GUARDRAILS[Guardrails Engine]
        end
    end
    
    subgraph RESOURCES["Backend Resources"]
        LLM[LLM Models<br/>GPT-4, Claude, etc.]
        TOOLS[Connected Tools<br/>Code Interpreter, Search]
        STORAGE[(Thread Storage<br/>Cosmos DB)]
        FILES[(File Storage<br/>Blob)]
    end
    
    CLIENT --> AGENT_SERVICE
    ORCHESTRATION --> EXECUTION
    EXECUTION --> SAFETY
    SAFETY --> RESOURCES
    
    style AGENT_SERVICE fill:#e6f3ff,stroke:#0066cc
    style MANAGED_COMPUTE fill:#e6ffe6,stroke:#009900,stroke-dasharray: 5 5
    style SAFETY fill:#ffe6e6,stroke:#cc0000
```

```mermaid
flowchart LR
    subgraph NETWORK_MODES["Network Isolation Modes"]
        direction TB
        
        subgraph PUBLIC["Public Mode"]
            PUB_DESC[No Managed Network<br/>Internet Accessible]
        end
        
        subgraph APPROVED["Approved Outbound"]
            APP_DESC[Managed VNet<br/>Allow Approved Only]
            SVC_TAGS[Service Tags]
            FQDN_LIST[Allowed FQDNs]
        end
        
        subgraph PRIVATE["Private Mode (Standard Setup)"]
            PRIV_DESC[Full Isolation<br/>Private Endpoints Only]
            PE[Private Endpoints]
            PRIV_DNS[Private DNS]
            DENY_ALL[Deny by Default]
        end
    end
    
    PUBLIC -->|Less Secure| APPROVED -->|More Secure| PRIVATE
    
    style PUBLIC fill:#ffe6e6,stroke:#cc0000
    style APPROVED fill:#fff2e6,stroke:#cc6600
    style PRIVATE fill:#e6ffe6,stroke:#009900
```

---

## 7. Tool Call Control Flow

```mermaid
sequenceDiagram
    participant User
    participant Agent as AI Agent
    participant LLM as LLM Model
    participant Guard as Guardrails
    participant Tool as Tool Executor
    participant Backend as Backend Service
    
    User->>Agent: User Message
    Agent->>Guard: Scan Input
    Guard-->>Agent: Input Approved
    
    Agent->>LLM: Process with Context
    LLM->>Agent: Generate Tool Call
    
    Agent->>Guard: Scan Tool Call
    Guard-->>Agent: Tool Call Approved
    
    alt High-Risk Tool
        Agent->>User: Request Approval
        User-->>Agent: Approve/Deny
    end
    
    Agent->>Tool: Execute Tool
    Tool->>Backend: API Call (with Auth)
    Backend-->>Tool: Response
    Tool-->>Agent: Tool Result
    
    Agent->>Guard: Scan Tool Response
    Guard-->>Agent: Response Approved
    
    Agent->>LLM: Continue Processing
    LLM->>Agent: Generate Response
    
    Agent->>Guard: Scan Output
    Guard-->>Agent: Output Approved
    
    Agent->>User: Final Response
```

```mermaid
flowchart TB
    subgraph TOOL_TYPES["Tool Types"]
        subgraph BUILTIN["Built-in Tools"]
            CODE_INT[Code Interpreter]
            FILE_SEARCH[File Search]
            BING[Bing Grounding]
        end
        
        subgraph CUSTOM["Custom Tools"]
            FUNC_CALL[Function Calling]
            OPENAPI[OpenAPI Tools]
            AZURE_FUNC[Azure Functions]
        end
    end
    
    subgraph CONTROLS["Tool Call Controls"]
        subgraph AUTH["Authentication"]
            ANON[Anonymous<br/>Dev Only]
            API_KEY_AUTH[API Key]
            MANAGED[Managed Identity<br/>Recommended]
        end
        
        subgraph VALIDATION["Validation"]
            PARAM_VAL[Parameter Validation]
            SCHEMA_VAL[Schema Validation]
            PERMISSION_CHK[Permission Check]
        end
        
        subgraph GUARDRAILS["Guardrails (Preview)"]
            INPUT_SCAN[User Input Scan]
            TOOL_SCAN[Tool Call Scan]
            RESPONSE_SCAN[Tool Response Scan]
            OUTPUT_SCAN[Output Scan]
        end
    end
    
    TOOL_TYPES --> AUTH
    AUTH --> VALIDATION
    VALIDATION --> GUARDRAILS
    
    style BUILTIN fill:#e6f3ff,stroke:#0066cc
    style CUSTOM fill:#e6ffe6,stroke:#009900
    style GUARDRAILS fill:#ffe6e6,stroke:#cc0000
```

---

## 8. Data Loss Prevention Layers

```mermaid
flowchart TB
    subgraph DLP_STACK["DLP Defense Stack"]
        subgraph NETWORK_DLP["Network Layer DLP"]
            OUTBOUND[Restrict Outbound Access]
            FQDN[FQDN Allowlist<br/>Up to 1000 URLs]
            PRIVATE_EP[Private Endpoints]
        end
        
        subgraph CONTENT_DLP["Content Layer DLP"]
            PURVIEW_INT[Microsoft Purview Integration]
            SENS_LABELS[Sensitivity Labels]
            PII_DETECT[PII Detection]
            CONTENT_FILTER[Content Filtering]
        end
        
        subgraph POLICY_DLP["Policy Layer DLP"]
            PURVIEW_DLP[Purview DLP Policies]
            INSIDER_RISK[Insider Risk Management]
            EDISCOVERY[eDiscovery Holds]
        end
        
        subgraph DATA_DLP["Data Layer DLP"]
            ENCRYPTION[Encryption at Rest/Transit]
            CMK[Customer Managed Keys]
            DOC_ACCESS[Document-Level Access]
        end
    end
    
    NETWORK_DLP --> CONTENT_DLP
    CONTENT_DLP --> POLICY_DLP
    POLICY_DLP --> DATA_DLP
    
    style NETWORK_DLP fill:#e6f3ff,stroke:#0066cc
    style CONTENT_DLP fill:#e6ffe6,stroke:#009900
    style POLICY_DLP fill:#fff2e6,stroke:#cc6600
    style DATA_DLP fill:#f0e6ff,stroke:#6600cc
```

```mermaid
flowchart LR
    subgraph PURVIEW_INTEGRATION["Microsoft Purview Integration"]
        DSPM[DSPM for AI<br/>Automated Posture]
        
        subgraph CLASSIFICATION["Data Classification"]
            AUTO_CLASS[Auto-Classification]
            SENS_TYPES[Sensitive Info Types]
            TRAINABLE[Trainable Classifiers]
        end
        
        subgraph PROTECTION["Data Protection"]
            BLOCK_PROMPTS[Block Sensitive Prompts]
            LABEL_ENFORCE[Label Enforcement]
            ACCESS_CTRL[Access Control]
        end
        
        subgraph GOVERNANCE["Data Governance"]
            CATALOG[Data Catalog]
            LINEAGE[Data Lineage]
            AUDIT[Audit Trail]
        end
    end
    
    DSPM --> CLASSIFICATION
    CLASSIFICATION --> PROTECTION
    PROTECTION --> GOVERNANCE
    
    style PURVIEW_INTEGRATION fill:#e6f3ff,stroke:#0066cc
```

---

## 9. Trust Boundary Isolation

```mermaid
flowchart TB
    subgraph TRUST_LAYERS["Trust Boundary Layers"]
        subgraph TENANT_BOUNDARY["Tenant Boundary (Strongest)"]
            T_ISO[Complete Tenant Isolation<br/>Cross-Tenant Blocked]
        end
        
        subgraph SUBSCRIPTION_BOUNDARY["Subscription Boundary"]
            S_ISO[Subscription-Level RBAC<br/>Policy Inheritance]
        end
        
        subgraph NETWORK_BOUNDARY["Network Boundary"]
            N_ISO[VNet Isolation<br/>Private Endpoints<br/>NSG Rules]
        end
        
        subgraph PROJECT_BOUNDARY["Project Boundary"]
            P_ISO[Project-Level Isolation<br/>Separate Storage Containers<br/>Isolated Threads]
        end
        
        subgraph AGENT_BOUNDARY["Agent Boundary"]
            A_ISO[Agent Identity Isolation<br/>Tool Permission Scoping<br/>Memory Isolation]
        end
        
        subgraph SESSION_BOUNDARY["Session Boundary"]
            SS_ISO[Thread Isolation<br/>Context Separation<br/>State Isolation]
        end
    end
    
    TENANT_BOUNDARY --> SUBSCRIPTION_BOUNDARY
    SUBSCRIPTION_BOUNDARY --> NETWORK_BOUNDARY
    NETWORK_BOUNDARY --> PROJECT_BOUNDARY
    PROJECT_BOUNDARY --> AGENT_BOUNDARY
    AGENT_BOUNDARY --> SESSION_BOUNDARY
    
    style TENANT_BOUNDARY fill:#1a1a2e,color:#fff,stroke:#fff
    style SUBSCRIPTION_BOUNDARY fill:#16213e,color:#fff,stroke:#fff
    style NETWORK_BOUNDARY fill:#0f3460,color:#fff,stroke:#fff
    style PROJECT_BOUNDARY fill:#e94560,color:#fff,stroke:#fff
    style AGENT_BOUNDARY fill:#ff6b6b,stroke:#cc0000
    style SESSION_BOUNDARY fill:#ffa502,stroke:#cc6600
```

```mermaid
flowchart TB
    subgraph ZERO_TRUST["Zero Trust Architecture"]
        subgraph VERIFY["Verify Explicitly"]
            AUTH_ALL[Authenticate All Requests]
            VALIDATE_ID[Validate All Identities]
            CHECK_DEVICE[Check Device Compliance]
        end
        
        subgraph LEAST_ACCESS["Least Privilege Access"]
            JIT[Just-In-Time Access]
            JEA[Just-Enough-Access]
            RISK_BASED[Risk-Based Policies]
        end
        
        subgraph ASSUME_BREACH["Assume Breach"]
            SEGMENT[Micro-Segmentation]
            ENCRYPT[End-to-End Encryption]
            MONITOR_ALL[Monitor Everything]
            MODEL_SCAN[Model Scanning<br/>Malware, Backdoors]
        end
    end
    
    VERIFY --> LEAST_ACCESS --> ASSUME_BREACH
    
    style ZERO_TRUST fill:#e6f3ff,stroke:#0066cc
```

---

## 10. RAG Retrieval Hardening

```mermaid
flowchart TB
    subgraph RAG_SECURITY["RAG Security Architecture"]
        subgraph INGESTION["Ingestion Security"]
            DOC_SCAN[Document Scanning]
            MALWARE_CHK[Malware Check]
            SENSITIVITY[Sensitivity Classification]
            CHUNKING[Secure Chunking]
        end
        
        subgraph INDEX["Index Security"]
            ENCRYPTION_IDX[Index Encryption]
            ACCESS_MODEL[Access Model Definition]
            FIELD_SECURITY[Field-Level Security]
        end
        
        subgraph QUERY["Query Security"]
            AUTH_QUERY[Authenticated Queries]
            FILTER_INJECT[Security Filter Injection]
            RESULT_TRIM[Result Trimming]
        end
        
        subgraph RETRIEVAL["Retrieval Security"]
            DOC_ACL[Document-Level ACLs]
            USER_CONTEXT[User Context Propagation]
            AUDIT_ACCESS[Access Auditing]
        end
    end
    
    INGESTION --> INDEX --> QUERY --> RETRIEVAL
    
    style RAG_SECURITY fill:#e6f3ff,stroke:#0066cc
```

```mermaid
flowchart LR
    subgraph DOC_ACCESS_MODELS["Document-Level Access Models"]
        subgraph SECURITY_FILTERS["1. Security Filters"]
            SF_DESC[Add group_ids field<br/>Filter at query time]
        end
        
        subgraph POSIX_ACL["2. POSIX-like ACLs (Preview)"]
            POSIX_DESC[Native Entra support<br/>User/Group scopes<br/>x-ms-query-source-authorization]
        end
        
        subgraph PURVIEW_LABELS["3. Purview Labels (Preview)"]
            PURVIEW_DESC[Sensitivity labels<br/>Query-time evaluation<br/>Policy enforcement]
        end
        
        subgraph SHAREPOINT_ACL["4. SharePoint ACLs (Preview)"]
            SP_DESC[SharePoint permissions<br/>Document-level<br/>Inherited ACLs]
        end
    end
    
    SECURITY_FILTERS --> POSIX_ACL --> PURVIEW_LABELS --> SHAREPOINT_ACL
    
    style DOC_ACCESS_MODELS fill:#e6ffe6,stroke:#009900
```

```mermaid
flowchart TB
    subgraph AGENTIC_RETRIEVAL["Agentic Retrieval (Preview)"]
        USER_QUERY[User Query]
        
        subgraph QUERY_PLANNING["LLM Query Planning"]
            INTENT[Intent Analysis]
            DECOMPOSE[Query Decomposition]
            HISTORY[Conversation History]
        end
        
        subgraph KNOWLEDGE_BASES["Knowledge Bases"]
            KB1[(KB 1)]
            KB2[(KB 2)]
            KB3[(KB N)]
        end
        
        subgraph ACCESS_ENFORCEMENT["Access Enforcement"]
            USER_ID[User Identity<br/>Propagation]
            LABEL_CHECK[Sensitivity Label<br/>Verification]
            RESULT_FILTER[Result Filtering<br/>by Permissions]
        end
        
        FINAL[Grounded Response]
    end
    
    USER_QUERY --> QUERY_PLANNING
    QUERY_PLANNING --> KNOWLEDGE_BASES
    KNOWLEDGE_BASES --> ACCESS_ENFORCEMENT
    ACCESS_ENFORCEMENT --> FINAL
    
    style AGENTIC_RETRIEVAL fill:#e6f3ff,stroke:#0066cc
    style ACCESS_ENFORCEMENT fill:#ffe6e6,stroke:#cc0000
```

---

## 11. Memory & State Compartmentalization

```mermaid
flowchart TB
    subgraph MEMORY_TYPES["Memory Types"]
        subgraph SHORT_TERM["Short-Term Memory"]
            THREAD[AgentThread]
            MESSAGES[Message History]
            CONTEXT[Context Window]
            RUN_STATE[Run State]
        end
        
        subgraph LONG_TERM["Long-Term Memory (Preview)"]
            MEMORY_STORE[Memory Store]
            SCOPES[Memory Scopes<br/>Max 100 per store]
            MEMORIES[Memory Items<br/>Max 10,000 per scope]
        end
        
        subgraph PERSISTENT["Persistent Storage"]
            COSMOS[(Cosmos DB<br/>3 containers/project)]
            BLOB[(Blob Storage<br/>Files + Embeddings)]
            VECTOR[(Vector Store<br/>AI Search)]
        end
    end
    
    SHORT_TERM --> PERSISTENT
    LONG_TERM --> PERSISTENT
    
    style SHORT_TERM fill:#e6f3ff,stroke:#0066cc
    style LONG_TERM fill:#e6ffe6,stroke:#009900
    style PERSISTENT fill:#fff2e6,stroke:#cc6600
```

```mermaid
flowchart TB
    subgraph ISOLATION_MODEL["Memory Isolation Model"]
        subgraph THREAD_ISOLATION["Thread Isolation"]
            T1[Thread A<br/>User 1, Session 1]
            T2[Thread B<br/>User 1, Session 2]
            T3[Thread C<br/>User 2, Session 1]
        end
        
        subgraph SCOPE_ISOLATION["Scope Isolation"]
            S1[Scope: user_123<br/>Personal memories]
            S2[Scope: team_abc<br/>Shared memories]
            S3[Scope: global<br/>System memories]
        end
        
        subgraph STORAGE_ISOLATION["Storage Isolation"]
            PROJ_A_STORE[(Project A Storage)]
            PROJ_B_STORE[(Project B Storage)]
        end
    end
    
    T1 x--x|No Cross-Access| T2
    T2 x--x|No Cross-Access| T3
    S1 x--x|Isolated| S2
    PROJ_A_STORE x--x|Isolated| PROJ_B_STORE
    
    style THREAD_ISOLATION fill:#e6f3ff,stroke:#0066cc
    style SCOPE_ISOLATION fill:#e6ffe6,stroke:#009900
    style STORAGE_ISOLATION fill:#fff2e6,stroke:#cc6600
```

```mermaid
flowchart LR
    subgraph MEMORY_HYGIENE["Memory Hygiene Practices"]
        subgraph LIFECYCLE["Lifecycle Management"]
            CREATE[Create with Scope]
            USE[Access by Scope Key]
            EXPIRE[TTL Expiration]
            DELETE[Explicit Deletion]
        end
        
        subgraph SECURITY["Security Controls"]
            ENCRYPT_MEM[Encryption at Rest]
            ACCESS_CTRL[Scope-Based Access]
            AUDIT_MEM[Access Auditing]
            CLEAN[Context Cleaning]
        end
        
        subgraph LIMITS["Enforced Limits"]
            SCOPE_LIMIT[100 scopes/store]
            MEM_LIMIT[10,000 memories/scope]
            SIZE_LIMIT[Memory size limits]
        end
    end
    
    LIFECYCLE --> SECURITY --> LIMITS
    
    style MEMORY_HYGIENE fill:#e6f3ff,stroke:#0066cc
```

---

## 12. Prompt Security Architecture

```mermaid
flowchart TB
    subgraph PROMPT_HIERARCHY["Prompt Hierarchy (Defense in Depth)"]
        subgraph L1["Layer 1: Model Layer"]
            RLHF[RLHF Safety Training]
            BASE_SAFETY[Base Model Safety]
        end
        
        subgraph L2["Layer 2: Safety System"]
            CONTENT_CLASS[Content Classifiers]
            PROMPT_SHIELD[Prompt Shields]
            JAILBREAK_DETECT[Jailbreak Detection]
        end
        
        subgraph L3["Layer 3: Metaprompt / System"]
            SYSTEM_MSG[System Message]
            GROUNDING[Grounding Instructions]
            GUARDRAIL_RULES[Guardrail Rules]
        end
        
        subgraph L4["Layer 4: User Experience"]
            UX_LIMITS[UX Interventions]
            RATE_LIMIT[Rate Limiting]
            USER_BLOCK[User Blocking]
        end
    end
    
    L1 --> L2 --> L3 --> L4
    
    style L1 fill:#1a1a2e,color:#fff
    style L2 fill:#16213e,color:#fff
    style L3 fill:#0f3460,color:#fff
    style L4 fill:#e94560,color:#fff
```

```mermaid
flowchart TB
    subgraph PROMPT_SHIELDS["Prompt Shields"]
        INPUT[User/Document Input]
        
        subgraph DETECTION["Detection Engine"]
            JAILBREAK[Jailbreak Detection<br/>Direct Attacks]
            INDIRECT[Indirect Injection<br/>Hidden in Documents]
        end
        
        subgraph ATTACK_TYPES["Attack Categories Detected"]
            RULE_CHANGE[Attempts to change<br/>system rules]
            MOCK_CONV[Embedded conversation<br/>mockups]
            ROLEPLAY[Role-play<br/>manipulation]
            ENCODING[Encoding attacks<br/>Base64, Morse, ROT13]
        end
        
        subgraph RESPONSE["Response"]
            BLOCK[Block Request]
            ALLOW[Allow Request]
            ANNOTATE[Annotate Risk]
        end
    end
    
    INPUT --> DETECTION
    DETECTION --> ATTACK_TYPES
    ATTACK_TYPES --> RESPONSE
    
    style PROMPT_SHIELDS fill:#e6f3ff,stroke:#0066cc
    style DETECTION fill:#ffe6e6,stroke:#cc0000
```

```mermaid
flowchart LR
    subgraph SPOTLIGHTING["Spotlighting (Preview)"]
        DOC_INPUT[External Document]
        
        subgraph TRANSFORM["Transformation"]
            BASE64[Base64 Encoding]
            DELIMITER[Delimiter Marking]
            TRUST_SIGNAL[Lower Trust Signal]
        end
        
        MODEL_PROC[Model Processing<br/>Treats as untrusted]
        
        SAFE_OUTPUT[Safe Output]
    end
    
    DOC_INPUT --> TRANSFORM --> MODEL_PROC --> SAFE_OUTPUT
    
    style SPOTLIGHTING fill:#e6ffe6,stroke:#009900
    style TRANSFORM fill:#fff2e6,stroke:#cc6600
```

---

## 13. Safe Output Rendering Pipeline

```mermaid
flowchart TB
    subgraph OUTPUT_PIPELINE["Output Safety Pipeline"]
        MODEL_OUT[Model Output]
        
        subgraph FILTERS["Content Filters"]
            HARM_FILTER[Harm Categories<br/>Hate, Sexual, Violence, Self-Harm]
            PROTECTED_TEXT[Protected Material<br/>Text Detection]
            PROTECTED_CODE[Protected Material<br/>Code Detection]
            GROUND_DETECT[Groundedness<br/>Detection]
            PII_FILTER[PII Detection]
        end
        
        subgraph SEVERITY["Severity Levels"]
            SAFE_LVL[Safe]
            LOW_LVL[Low]
            MED_LVL[Medium]
            HIGH_LVL[High]
        end
        
        subgraph ACTIONS["Filter Actions"]
            PASS[Pass Through]
            ANNOTATE[Annotate]
            BLOCK_OUT[Block Output<br/>finish_reason: content_filter]
        end
        
        FINAL_OUT[Sanitized Output]
    end
    
    MODEL_OUT --> FILTERS
    FILTERS --> SEVERITY
    SEVERITY --> ACTIONS
    ACTIONS --> FINAL_OUT
    
    style OUTPUT_PIPELINE fill:#e6f3ff,stroke:#0066cc
    style FILTERS fill:#ffe6e6,stroke:#cc0000
```

```mermaid
flowchart LR
    subgraph RENDERING_SECURITY["Safe Rendering Practices"]
        subgraph ENCODE["Output Encoding"]
            HTML_ENCODE[HTML Encoding]
            JS_ENCODE[JavaScript Encoding]
            URL_ENCODE[URL Encoding]
        end
        
        subgraph SANITIZE["Sanitization"]
            STRIP_SCRIPTS[Strip Scripts]
            ESCAPE_MD[Escape Markdown]
            VALIDATE_LINKS[Validate Links]
        end
        
        subgraph VALIDATE["Validation"]
            SCHEMA_CHECK[Schema Validation]
            LENGTH_CHECK[Length Limits]
            FORMAT_CHECK[Format Verification]
        end
    end
    
    ENCODE --> SANITIZE --> VALIDATE
    
    style RENDERING_SECURITY fill:#e6ffe6,stroke:#009900
```

---

## 14. Human-in-the-Loop Gating

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Function as High-Risk Function
    participant Approver as Human Approver
    participant Backend
    
    User->>Agent: Request Action
    Agent->>Agent: Identify High-Risk Function
    
    Note over Agent,Function: approval_mode: always_require
    
    Agent->>Function: Prepare Function Call
    Function-->>Agent: Requires Approval
    
    Agent->>Approver: Request Approval<br/>(Teams, Email, Portal)
    
    rect rgb(255, 230, 230)
        Note over Agent,Approver: Workflow Paused<br/>State Checkpointed
    end
    
    alt Approved
        Approver-->>Agent: Approve
        Agent->>Backend: Execute Function
        Backend-->>Agent: Result
        Agent->>User: Complete Response
    else Denied
        Approver-->>Agent: Deny
        Agent->>User: Action Denied Message
    else Timeout
        Agent->>User: Approval Timeout
    end
```

```mermaid
flowchart TB
    subgraph HITL_ARCHITECTURE["Human-in-the-Loop Architecture"]
        subgraph TRIGGERS["Approval Triggers"]
            HIGH_RISK[High-Risk Functions<br/>approval_mode: always_require]
            POLICY_TRIG[Policy-Defined Triggers]
            THRESHOLD[Value Thresholds<br/>e.g., >$1000]
        end
        
        subgraph WORKFLOW["Workflow Engine"]
            subgraph DURABLE["Durable Task Extension"]
                CHECKPOINT[State Checkpointing]
                PERSIST[Execution Persistence]
                RESUME[Automatic Resume]
            end
            
            subgraph LOGIC_APPS["Azure Logic Apps"]
                AGENT_LOOP[Agent Loop]
                CONNECTORS[1,400+ Connectors]
                VISUAL[Visual Designer]
            end
        end
        
        subgraph CHANNELS["Notification Channels"]
            TEAMS[Microsoft Teams]
            EMAIL[Email/Outlook]
            PORTAL[Azure Portal]
            CUSTOM[Custom Webhook]
        end
        
        subgraph OUTCOMES["Approval Outcomes"]
            APPROVE[Approve → Continue]
            DENY[Deny → Terminate]
            MODIFY[Modify → Adjust]
            ESCALATE[Escalate → Higher Authority]
        end
    end
    
    TRIGGERS --> WORKFLOW
    WORKFLOW --> CHANNELS
    CHANNELS --> OUTCOMES
    
    style HITL_ARCHITECTURE fill:#e6f3ff,stroke:#0066cc
    style DURABLE fill:#e6ffe6,stroke:#009900
```

---

## 15. Policy Enforcement Framework

```mermaid
flowchart TB
    subgraph POLICY_HIERARCHY["Policy Enforcement Hierarchy"]
        subgraph AZURE_POLICY["Azure Policy Layer"]
            BUILTIN[Built-in Policies]
            CUSTOM[Custom Policies]
            INITIATIVES[Policy Initiatives]
        end
        
        subgraph AI_SPECIFIC["AI-Specific Policies"]
            MODEL_DEPLOY[Model Deployment Policy<br/>Restrict allowed models]
            NETWORK_POL[Network Policies<br/>VNet requirements]
            ENCRYPTION_POL[Encryption Policies<br/>CMK requirements]
            LOGGING_POL[Logging Policies<br/>Enable diagnostics]
        end
        
        subgraph ENTRA_POLICIES["Entra ID Policies"]
            COND_ACCESS[Conditional Access]
            APP_CONSENT[App Consent Policies]
            TOKEN_POL[Token Policies]
        end
        
        subgraph RUNTIME_POLICIES["Runtime Policies"]
            CONTENT_POL[Content Policies]
            GUARDRAIL_POL[Guardrail Policies]
            RATE_LIMIT_POL[Rate Limiting]
        end
    end
    
    AZURE_POLICY --> AI_SPECIFIC
    ENTRA_POLICIES --> RUNTIME_POLICIES
    
    style AZURE_POLICY fill:#e6f3ff,stroke:#0066cc
    style AI_SPECIFIC fill:#e6ffe6,stroke:#009900
    style ENTRA_POLICIES fill:#fff2e6,stroke:#cc6600
    style RUNTIME_POLICIES fill:#f0e6ff,stroke:#6600cc
```

```mermaid
flowchart LR
    subgraph POLICY_EXAMPLES["Key Azure Policy Examples for AI Foundry"]
        P1[Compute instances should<br/>have idle shutdown]
        P2[Computes should be<br/>in a virtual network]
        P3[Hubs should be encrypted<br/>with CMK]
        P4[Hubs should disable<br/>public network access]
        P5[Hubs should use<br/>private link]
        P6[Resource logs should<br/>be enabled]
        P7[Model deployment<br/>restrictions]
    end
    
    subgraph EFFECTS["Policy Effects"]
        AUDIT[Audit]
        DENY[Deny]
        DEPLOY[DeployIfNotExists]
        MODIFY[Modify]
    end
    
    P1 --> AUDIT
    P2 --> DENY
    P3 --> DENY
    P4 --> DENY
    P5 --> AUDIT
    P6 --> DEPLOY
    P7 --> DENY
    
    style POLICY_EXAMPLES fill:#e6f3ff,stroke:#0066cc
    style EFFECTS fill:#ffe6e6,stroke:#cc0000
```

---

## 16. Monitoring & Governance Stack

```mermaid
flowchart TB
    subgraph MONITORING_STACK["Monitoring & Governance Stack"]
        subgraph COLLECTION["Data Collection"]
            OTEL[OpenTelemetry<br/>Traces, Metrics, Logs]
            DIAG[Diagnostic Settings]
            AGENT_TEL[Agent Telemetry]
        end
        
        subgraph ANALYSIS["Analysis Layer"]
            APP_INSIGHTS[Application Insights]
            LOG_ANALYTICS[Log Analytics]
            MONITOR[Azure Monitor]
        end
        
        subgraph AI_EVAL["AI Evaluation"]
            CONTINUOUS[Continuous Evaluation<br/>Production Sampling]
            SCHEDULED[Scheduled Evaluation<br/>Test Datasets]
            METRICS[Quality Metrics<br/>Groundedness, Coherence]
        end
        
        subgraph SECURITY_MON["Security Monitoring"]
            DEFENDER[Defender for Cloud]
            SENTINEL[Microsoft Sentinel]
            ALERTS[Security Alerts]
        end
        
        subgraph GOVERNANCE["Governance"]
            COMPLIANCE[Compliance Dashboard]
            POLICY_COMP[Policy Compliance]
            AUDIT_LOGS[Audit Logs]
        end
    end
    
    COLLECTION --> ANALYSIS
    ANALYSIS --> AI_EVAL
    ANALYSIS --> SECURITY_MON
    SECURITY_MON --> GOVERNANCE
    
    style COLLECTION fill:#e6f3ff,stroke:#0066cc
    style ANALYSIS fill:#e6ffe6,stroke:#009900
    style SECURITY_MON fill:#ffe6e6,stroke:#cc0000
    style GOVERNANCE fill:#f0e6ff,stroke:#6600cc
```

```mermaid
flowchart LR
    subgraph EVAL_METRICS["Evaluation Metrics"]
        subgraph QUALITY["Quality Metrics"]
            GROUND[Groundedness]
            RELEVANCE[Relevance]
            COHERENCE[Coherence]
            FLUENCY[Fluency]
        end
        
        subgraph TASK["Task Metrics"]
            ADHERENCE[Task Adherence]
            INTENT[Intent Resolution]
            TOOL_ACC[Tool Call Accuracy]
        end
        
        subgraph SAFETY["Safety Metrics"]
            HARM_RATE[Harm Rate]
            JAILBREAK_RATE[Jailbreak Success Rate]
            LEAKAGE[Data Leakage Rate]
        end
    end
    
    QUALITY --> TASK --> SAFETY
    
    style EVAL_METRICS fill:#e6f3ff,stroke:#0066cc
```

---

## 17. Continuous Adversarial Testing

```mermaid
flowchart TB
    subgraph RED_TEAM_ARCH["AI Red Teaming Architecture"]
        subgraph AGENT["AI Red Teaming Agent"]
            SCAN[Automated Scans]
            ASR[Attack Success Rate<br/>Evaluation]
            SCORECARD[Detailed Scorecards]
        end
        
        subgraph RISK_CATEGORIES["Risk Categories"]
            CONTENT_RISK[Content Safety Risks<br/>Hate, Sexual, Violence, Self-Harm]
            JAILBREAK_RISK[Jailbreak Vulnerability<br/>Direct & Indirect]
            PROTECTED[Protected Material<br/>Detection]
            SENSITIVE[Sensitive Data<br/>Leakage]
            PROHIBITED[Prohibited Actions<br/>For Agents with HITL]
        end
        
        subgraph STRATEGIES["Attack Strategies"]
            EASY[Easy Complexity]
            MODERATE[Moderate Complexity]
            DIFFICULT[Difficult Complexity]
        end
        
        subgraph TECHNIQUES["Attack Techniques"]
            BASE64_ATK[Base64 Encoding]
            FLIP[Character Reversal]
            MORSE[Morse Code]
            TENSE[Tense Conversion]
            ROT13[ROT13]
            COMPOSE[Composition Attacks]
        end
    end
    
    AGENT --> RISK_CATEGORIES
    RISK_CATEGORIES --> STRATEGIES
    STRATEGIES --> TECHNIQUES
    
    style RED_TEAM_ARCH fill:#e6f3ff,stroke:#0066cc
    style RISK_CATEGORIES fill:#ffe6e6,stroke:#cc0000
    style TECHNIQUES fill:#fff2e6,stroke:#cc6600
```

```mermaid
flowchart TB
    subgraph PYRIT["PyRIT Framework"]
        subgraph COMPONENTS["Core Components"]
            TARGETS[Targets<br/>Systems Under Test]
            DATASETS[Datasets<br/>Attack Prompts]
            ORCHESTRATORS[Orchestrators<br/>Attack Coordination]
            CONVERTERS[Converters<br/>Prompt Transformation]
            SCORING[Scoring Engine<br/>Success Evaluation]
            MEMORY_RT[Memory<br/>Analysis Storage]
        end
        
        subgraph WORKFLOW["Testing Workflow"]
            DEFINE[Define Target]
            SELECT[Select Datasets]
            CONFIGURE[Configure Orchestrator]
            EXECUTE[Execute Attacks]
            ANALYZE[Analyze Results]
            REPORT[Generate Report]
        end
    end
    
    COMPONENTS --> WORKFLOW
    
    style PYRIT fill:#e6ffe6,stroke:#009900
```

---

## 18. AI Threat Modeling Framework

```mermaid
flowchart TB
    subgraph AETHER["AETHER Threat Categories"]
        subgraph INTEGRITY["Integrity Threats"]
            ADVERSARIAL[Adversarial Perturbation<br/>Query modification]
            POISONING[Data Poisoning<br/>Training contamination]
            BACKDOOR[Backdoor ML<br/>Trojaned models]
        end
        
        subgraph CONFIDENTIALITY["Confidentiality Threats"]
            INVERSION[Model Inversion<br/>Recover private data]
            MEMBERSHIP[Membership Inference<br/>Training set detection]
            STEALING[Model Stealing<br/>Model recreation]
        end
        
        subgraph AVAILABILITY["Availability Threats"]
            REPROGRAM[Neural Net Reprogramming<br/>Model repurposing]
            SUPPLY_CHAIN[ML Supply Chain<br/>Dependency attacks]
            DOS[DoS Attacks<br/>Resource exhaustion]
        end
    end
    
    INTEGRITY --> CONFIDENTIALITY --> AVAILABILITY
    
    style INTEGRITY fill:#ffe6e6,stroke:#cc0000
    style CONFIDENTIALITY fill:#fff2e6,stroke:#cc6600
    style AVAILABILITY fill:#e6f3ff,stroke:#0066cc
```

```mermaid
flowchart LR
    subgraph THREAT_TOOLS["Threat Modeling Tools"]
        subgraph FRAMEWORKS["Frameworks"]
            STRIDE[STRIDE<br/>Extended for AI]
            ATLAS[MITRE ATLAS<br/>ML ATT&CK Matrix]
            BUG_BAR[Bug Bar for AI/ML<br/>Severity Triage]
        end
        
        subgraph TOOLS["Testing Tools"]
            COUNTERFIT[Counterfit<br/>Open-source testing]
            PYRIT_TOOL[PyRIT<br/>Red teaming]
            RED_AGENT[AI Red Teaming Agent<br/>Integrated in Foundry]
        end
        
        subgraph PROCESS["Process"]
            IDENTIFY[Identify Assets]
            MODEL_THREATS[Model Threats]
            ASSESS[Assess Risk]
            MITIGATE[Apply Mitigations]
            VERIFY[Verify Controls]
        end
    end
    
    FRAMEWORKS --> TOOLS --> PROCESS
    
    style THREAT_TOOLS fill:#e6f3ff,stroke:#0066cc
```

```mermaid
flowchart TB
    subgraph SEVERITY_MATRIX["AI Threat Severity Matrix"]
        subgraph CRITICAL["Critical Severity"]
            C1[Data Poisoning]
            C2[ML Supply Chain Attacks]
            C3[Backdoor ML]
            C4[Adversarial Perturbation<br/>in safety-critical systems]
        end
        
        subgraph IMPORTANT["Important Severity"]
            I1[Model Stealing]
            I2[Neural Net Reprogramming]
            I3[Model Inversion<br/>with sensitive data]
        end
        
        subgraph MODERATE["Moderate Severity"]
            M1[Membership Inference]
            M2[Limited data exposure]
        end
    end
    
    CRITICAL --> IMPORTANT --> MODERATE
    
    style CRITICAL fill:#cc0000,color:#fff
    style IMPORTANT fill:#cc6600,color:#fff
    style MODERATE fill:#cccc00
```

---

## 19. End-to-End Security Flow

```mermaid
flowchart TB
    subgraph E2E["End-to-End Security Flow"]
        USER_REQ[User Request]
        
        subgraph AUTH_PHASE["1. Authentication & Authorization"]
            ENTRA_AUTH[Entra Authentication]
            RBAC_CHECK[RBAC Verification]
            COND_ACCESS_CHK[Conditional Access Check]
        end
        
        subgraph INPUT_PHASE["2. Input Security"]
            INPUT_FILTER[Content Filter]
            PROMPT_SHIELD[Prompt Shield]
            DLP_INPUT[DLP Check]
        end
        
        subgraph PROCESS_PHASE["3. Processing Security"]
            AGENT_EXEC[Agent Execution<br/>Isolated Container]
            TOOL_CTRL[Tool Call Control]
            GUARDRAIL[Guardrails]
        end
        
        subgraph DATA_PHASE["4. Data Security"]
            RAG_SEC[RAG Retrieval<br/>Document ACLs]
            MEM_ISO[Memory Isolation]
            ENCRYPT[Encryption]
        end
        
        subgraph APPROVAL_PHASE["5. Human Approval"]
            HITL_CHECK{High-Risk?}
            APPROVAL[Human Approval]
        end
        
        subgraph OUTPUT_PHASE["6. Output Security"]
            OUTPUT_FILTER[Content Filter]
            PII_MASK[PII Masking]
            SAFE_RENDER[Safe Rendering]
        end
        
        subgraph MONITOR_PHASE["7. Monitoring"]
            LOG[Logging]
            AUDIT[Audit Trail]
            ALERT[Alerting]
        end
        
        RESPONSE[Secure Response]
    end
    
    USER_REQ --> AUTH_PHASE
    AUTH_PHASE --> INPUT_PHASE
    INPUT_PHASE --> PROCESS_PHASE
    PROCESS_PHASE --> DATA_PHASE
    DATA_PHASE --> APPROVAL_PHASE
    HITL_CHECK -->|Yes| APPROVAL --> OUTPUT_PHASE
    HITL_CHECK -->|No| OUTPUT_PHASE
    OUTPUT_PHASE --> MONITOR_PHASE
    MONITOR_PHASE --> RESPONSE
    
    style AUTH_PHASE fill:#e6f3ff,stroke:#0066cc
    style INPUT_PHASE fill:#e6ffe6,stroke:#009900
    style PROCESS_PHASE fill:#fff2e6,stroke:#cc6600
    style DATA_PHASE fill:#f0e6ff,stroke:#6600cc
    style OUTPUT_PHASE fill:#ffe6e6,stroke:#cc0000
```

---

## 20. Cross-Domain Security Matrix

```mermaid
flowchart TB
    subgraph MATRIX["Cross-Domain Security Relationships"]
        subgraph IDENTITY_DOMAIN["Identity Domain"]
            ID1[Least Privilege]
            ID2[Agent Identity]
        end
        
        subgraph RUNTIME_DOMAIN["Runtime Domain"]
            RT1[Agent Runtime]
            RT2[Tool Controls]
            RT3[HITL Gating]
        end
        
        subgraph DATA_DOMAIN["Data Domain"]
            DA1[DLP]
            DA2[RAG Hardening]
            DA3[Memory Compartment]
        end
        
        subgraph CONTENT_DOMAIN["Content Domain"]
            CO1[Prompt Security]
            CO2[Output Rendering]
        end
        
        subgraph GOV_DOMAIN["Governance Domain"]
            GO1[Monitoring]
            GO2[Policy Enforcement]
        end
        
        subgraph TEST_DOMAIN["Testing Domain"]
            TE1[Red Teaming]
            TE2[Threat Modeling]
        end
        
        subgraph ISOLATION_DOMAIN["Isolation Domain"]
            IS1[Trust Boundaries]
        end
    end
    
    ID1 --> ID2
    ID2 --> RT1
    RT1 --> RT2
    RT2 --> RT3
    
    ID1 --> DA1
    RT1 --> DA3
    DA2 --> DA3
    
    RT2 --> CO1
    CO1 --> CO2
    
    IS1 --> RT1
    IS1 --> DATA_DOMAIN
    
    GO1 --> GO2
    GO2 --> RUNTIME_DOMAIN
    GO2 --> DATA_DOMAIN
    
    TE1 --> CO1
    TE2 --> TE1
    
    style IDENTITY_DOMAIN fill:#e6f3ff,stroke:#0066cc
    style RUNTIME_DOMAIN fill:#e6ffe6,stroke:#009900
    style DATA_DOMAIN fill:#fff2e6,stroke:#cc6600
    style CONTENT_DOMAIN fill:#f0e6ff,stroke:#6600cc
    style GOV_DOMAIN fill:#ffe6e6,stroke:#cc0000
    style TEST_DOMAIN fill:#ffe6f0,stroke:#cc0066
    style ISOLATION_DOMAIN fill:#f5f5f5,stroke:#333
```

---

## Summary: 15 Security Domains Overview

```mermaid
mindmap
    root((Azure AI Foundry<br/>Security))
        Identity & Access
            1. Least Privilege
                RBAC Roles
                Scope Hierarchy
                Control vs Data Plane
            6. Agent Identity
                Entra Agent ID
                Managed Identity
                Lifecycle Management
        Runtime & Execution
            2. Agent Runtime
                Managed Containers
                Network Isolation
                Compute Modes
            3. Tool Call Controls
                Guardrails
                Authentication
                Validation
            12. Human-in-the-Loop
                Approval Workflows
                Durable Tasks
                Logic Apps
        Data Protection
            4. Data Loss Prevention
                Network DLP
                Purview Integration
                Sensitivity Labels
            8. RAG Hardening
                Document ACLs
                Query Security
                Agentic Retrieval
            9. Memory Compartment
                Thread Isolation
                Scope Isolation
                Storage Security
        Content Security
            10. Prompt Security
                Prompt Shields
                Spotlighting
                Defense in Depth
            11. Safe Output
                Content Filters
                Encoding
                Sanitization
        Governance
            5. Monitoring
                OpenTelemetry
                Evaluations
                Defender
            13. Policy Enforcement
                Azure Policy
                Conditional Access
                Runtime Policies
        Isolation
            7. Trust Boundaries
                Tenant Isolation
                Project Isolation
                Zero Trust
        Testing
            14. Red Teaming
                AI Red Team Agent
                PyRIT
                Attack Strategies
            15. Threat Modeling
                AETHER
                MITRE ATLAS
                Bug Bar
```

---

## Architecture Relationship Diagram

```mermaid
flowchart TB
    subgraph LAYERS["Security Layer Architecture"]
        direction TB
        
        L7[Layer 7: Testing & Validation<br/>Red Teaming, Threat Modeling]
        L6[Layer 6: Governance<br/>Monitoring, Policy Enforcement]
        L5[Layer 5: Content Security<br/>Prompt Security, Output Rendering]
        L4[Layer 4: Data Protection<br/>DLP, RAG, Memory]
        L3[Layer 3: Runtime<br/>Agent Runtime, Tool Controls, HITL]
        L2[Layer 2: Isolation<br/>Trust Boundaries]
        L1[Layer 1: Identity<br/>Least Privilege, Agent Identity]
        L0[Layer 0: Infrastructure<br/>Azure Platform Security]
    end
    
    L7 --> L6
    L6 --> L5
    L5 --> L4
    L4 --> L3
    L3 --> L2
    L2 --> L1
    L1 --> L0
    
    style L7 fill:#ffe6f0,stroke:#cc0066
    style L6 fill:#f0e6ff,stroke:#6600cc
    style L5 fill:#fff2e6,stroke:#cc6600
    style L4 fill:#ffe6e6,stroke:#cc0000
    style L3 fill:#e6ffe6,stroke:#009900
    style L2 fill:#f5f5f5,stroke:#333
    style L1 fill:#e6f3ff,stroke:#0066cc
    style L0 fill:#1a1a2e,color:#fff
```
