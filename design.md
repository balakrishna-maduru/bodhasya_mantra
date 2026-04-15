# Bodhasya Mantra - AI Agent System Design Document

## 1. Introduction

This document outlines the design for the Bodhasya Mantra system, an AI-powered platform enabling users to store, retrieve, update, and delete their data using natural language commands. The core objective is to provide a seamless, intuitive user experience without requiring knowledge of SQL or APIs, while ensuring robust data privacy, multi-tenancy, and scalability.

## 2. System Architecture

The system is structured into three primary layers, facilitating clear separation of concerns and modular development:

```
User (UI)
  ↓
Frontend Application (Web/Mobile)
  ↓
Backend Application (API Gateway, AI Agent, Tool Selector)
  ↓
KYCLI Storage Layer (Tenant-specific Workspaces, PostgreSQL + Vector DB)
  ↓
Response to User
```

### 2.1. Frontend Application (UI)
This layer provides the user interface for interaction. It handles:
- User login initiation via Google OAuth2.
- Displaying responses from the AI agent.
- Presenting data in a user-friendly format.

### 2.2. Backend Application (API/AI Agent)
This is the central intelligence and orchestration layer. It is responsible for:
- **Google OAuth2 Authentication:** Managing the user login flow and token validation.
- **AI Agent:** Interpreting natural language queries, identifying user intent, and extracting relevant entities (keys, values, scope).
- **Tool Selector:** Mapping identified intents to executable `kycli` operations.
- **Multi-Tenancy Enforcement:** Ensuring data isolation between tenants and individual users within a tenant.
- **Data Access Control:** Interacting with the `kycli` storage layer to perform CRUD operations.

### 2.3. KYCLI Storage Layer
This layer provides the persistent, high-performance, and encrypted storage for user data. It leverages:
- **`kycli` Workspaces:** Isolated SQLite databases for multi-tenancy.
- **PostgreSQL:** For structured data and potentially metadata.
- **Vector DB:** For semantic search capabilities, enabling "fuzzy" retrieval based on meaning.

## 3. User Authentication (Google OAuth2)

Users will authenticate using their existing Google accounts via OAuth2.

### 3.1. Authentication Flow
1.  The Frontend initiates the Google OAuth2 flow, redirecting the user to Google's login page.
2.  Upon successful authentication and user consent, Google redirects back to the Backend with an authorization code.
3.  The Backend exchanges this code for an ID Token and Access Token.
4.  The ID Token is validated and parsed to extract user information, including a unique Google User ID (`sub` claim) and email.

### 3.2. Role in Multi-Tenancy
The unique Google User ID (`sub`) will serve as the primary identifier for individual users. For multi-tenancy, the system will need to associate each user with a specific tenant. This association could be:
-   Derived from the user's email domain (e.g., `user@company.com` belongs to `company` tenant).
-   Managed through an internal user management system where Google IDs are linked to tenant IDs.
-   Provided as an additional claim during the OAuth flow if custom identity providers are used.

## 4. Data Storage and Multi-Tenancy with `kycli`

`kycli`'s workspace feature, which creates isolated SQLite databases, is central to implementing multi-tenancy and data isolation.

### 4.1. `kycli` Workspace Strategy

Each tenant (e.g., an organization or a specific project group) will be assigned its own dedicated `kycli` workspace.
-   **Workspace Naming:** Workspaces will be named using a unique, stable identifier for the tenant (e.g., `tenant_id_abc.db`). This ID is managed by the Backend.
-   **Tenant Master Key:** Each tenant's workspace will be encrypted with a unique `KYCLI_MASTER_KEY`. This key must be securely managed by the Backend (e.g., in a secrets manager) and provided to `Kycore` when accessing the tenant's data.

### 4.2. Data Isolation within Workspaces

Within a tenant's workspace, data will be further categorized as either user-specific (private) or tenant-shared.

-   **User-Specific Data:** Data intended for a single user will be stored using a key prefix that includes their unique Google User ID.
    -   **Key Naming Convention:** `user:<google_user_id>:<user_defined_key>`
    -   **Example:** `user:1234567890:shopping_list`
    -   **Enforcement:** The AI Agent/Backend is responsible for prepending this prefix to any user-specific data requests and ensuring that a user can only access data prefixed with their own ID.

-   **Tenant-Shared Data:** Data accessible to all users within a specific tenant will be stored under a common key naming convention.
    -   **Key Naming Convention:** `tenant_shared:<shared_key>` or simply `shared_key` if the tenant context is implicit.
    -   **Example:** `company_policy:remote_work`
    -   **Enforcement:** The AI Agent/Backend will determine if a request is for shared data and construct the key accordingly.

## 5. AI Agent Functionality

The AI Agent acts as the natural language interface to the `kycli` storage.

### 5.1. Natural Language Processing (NLP)
The AI Agent will perform the following NLP tasks:
-   **Intent Identification:** Determine the user's goal (e.g., `save`, `retrieve`, `delete`, `update`, `list`, `search`).
-   **Entity Extraction:** Parse the natural language to extract the `key` and `value` (if applicable) for the `kycli` operation.
-   **Scope Determination:** Crucially, infer whether the user's request pertains to their personal data or tenant-shared data.
    -   **Indicators for Personal Data:** Phrases like "my notes," "my preferences," "my shopping list."
    -   **Indicators for Tenant-Shared Data:** Phrases like "company policy," "team project," "shared document."
    -   **Ambiguity Handling:** If the scope is unclear, the AI Agent should prompt the user for clarification.

### 5.2. `kycli` Command Construction
Based on the NLP output and the user's authenticated context, the AI Agent will construct and execute `kycli` operations via its Python library interface.
-   **User Context:** The AI Agent always operates with the authenticated `google_user_id` and `tenant_id`.
-   **Workspace Selection:** The `db_path` for `Kycore` will be dynamically constructed using the `tenant_id` (e.g., `/path/to/kycli_data/{tenant_id}.db`).
-   **Key Construction:**
    -   For **personal data**: `key = f"user:{google_user_id}:{extracted_key}"`
    -   For **tenant-shared data**: `key = extracted_key` (or `f"tenant_shared:{extracted_key}"` for explicit separation).
-   **Encryption Key:** The `master_key` provided to `Kycore` will be the tenant's master key.

### 5.3. Example Interaction Flow

1.  **User Input:** "Hey AI, save my shopping list as milk, eggs, bread."
    -   **AI Agent Processing:**
        -   Identifies user `alice@example.com` (Google ID: `123`).
        -   Identifies tenant `xyz`.
        -   Intent: `save`.
        -   Key: `shopping_list`.
        -   Value: `milk, eggs, bread`.
        -   Scope: `personal` (due to "my shopping list").
    -   **`kycli` Operation:** `Kycore(db_path="xyz.db", master_key=tenant_xyz_key).save("user:123:shopping_list", "milk, eggs, bread")`

2.  **User Input:** "AI, what's the remote work policy?"
    -   **AI Agent Processing:**
        -   Identifies user `alice@example.com` (Google ID: `123`).
        -   Identifies tenant `xyz`.
        -   Intent: `get`.
        -   Key: `remote_work_policy`.
        -   Scope: `tenant-shared`.
    -   **`kycli` Operation:** `Kycore(db_path="xyz.db", master_key=tenant_xyz_key).getkey("company_policy:remote_work")`

3.  **User Input:** "AI, show me Bob's tasks."
    -   **AI Agent Processing:**
        -   Identifies user `alice@example.com`.
        -   Recognizes "Bob's tasks" as a request for another user's personal data.
        -   **Security Enforcement:** The AI Agent *denies* the request or asks for clarification (e.g., "Are you looking for a shared task list, or Bob's private tasks?"). This prevents unauthorized access at the application level.

## 6. Data Privacy and Security

Data privacy and security are paramount, implemented through `kycli`'s features and application-level logic.

-   **Workspace Isolation:** Each tenant's data resides in a completely separate `kycli` database file. This inherently prevents data leakage between different tenants.
-   **Zero-Trust Encryption:** `kycli` encrypts the *entire database file* using AES-GCM.
    -   **Tenant Master Key:** A unique `master_key` is used for each tenant's workspace. This key is critical and must be securely managed by the Backend (e.g., in a secrets vault, not hardcoded).
    -   **Opaque Files:** The `.db` files are opaque and cannot be opened by standard SQLite tools without the correct `master_key`.
-   **User-Specific Encryption (Optional Enhancement):** For an even higher level of privacy for personal data, an additional layer of encryption could be applied to the *value* of user-specific keys *before* `kycli`'s file-level encryption. This would use a key derived from the individual user's credentials, providing "double encryption" for sensitive personal data.
-   **Access Control (Application-Level):** While `kycli` provides workspace-level ACLs, the primary enforcement of user-specific data access within a tenant's workspace is handled by the Backend's AI Agent logic. It ensures that:
    -   Only the owner of a `user:<google_user_id>:` prefixed key can access or modify it.
    -   Requests for tenant-shared data are handled appropriately based on the user's role within the tenant (if roles are implemented).

## 7. Integration Details (Conceptual Python Code)

The Backend application will interact with `kycli` using its Python library.

```python
import os
from kycli import Kycore

# Placeholder for secure functions to get user/tenant info and master keys
def get_user_and_tenant_info(auth_token):
    # In a real system, this would decode the JWT, query a user management service, etc.
    return {'google_user_id': '1234567890', 'tenant_id': 'tenant_abc'}

def get_tenant_master_key(tenant_id):
    # This key should be retrieved from a secure vault (e.g., HashiCorp Vault, AWS Secrets Manager)
    # and NOT hardcoded or stored directly in the application.
    return f"super_secret_key_for_{tenant_id}"

class AIAgentBackend:
    def process_user_request(self, user_input: str, auth_token: str) -> str:
        user_info = get_user_and_tenant_info(auth_token)
        google_user_id = user_info['google_user_id']
        tenant_id = user_info['tenant_id']
        tenant_master_key = get_tenant_master_key(tenant_id)

        # Determine kycli db_path based on tenant
        kycli_data_root = os.environ.get("KYCLI_DB_PATH", "/var/kycli_data")
        tenant_db_path = os.path.join(kycli_data_root, f"{tenant_id}.db")

        # --- NLP Logic Placeholder ---
        # This is where a sophisticated AI model (e.g., LLM with function calling)
        # would parse the user_input to determine intent, key, value, and scope.
        # For demonstration, we'll simulate it.
        intent, extracted_key, extracted_value, is_personal_data = self._simulate_nlp(user_input, google_user_id)
        # --- End NLP Logic Placeholder ---

        if intent == "unauthorized_access":
            return "I cannot fulfill that request as it appears to be for another user's private data."

        # Construct kycli key based on scope
        if is_personal_data:
            kycli_key = f"user:{google_user_id}:{extracted_key}"
        else:
            kycli_key = f"tenant_shared:{extracted_key}" # Explicitly prefix shared data

        try:
            with Kycore(db_path=tenant_db_path, master_key=tenant_master_key) as kv:
                if intent == "save":
                    kv.save(kycli_key, extracted_value)
                    return f"Data saved for key '{extracted_key}' in your {'personal' if is_personal_data else 'shared'} space."
                elif intent == "get":
                    data = kv.getkey(kycli_key)
                    if data == "Key not found":
                        return f"No data found for '{extracted_key}'."
                    return f"Retrieved data for '{extracted_key}': {data}"
                elif intent == "delete":
                    kv.delete(kycli_key)
                    return f"Data for '{extracted_key}' deleted."
                elif intent == "update": # Assuming update is a patch operation for simplicity
                    kv.patch(kycli_key, extracted_value)
                    return f"Data for '{extracted_key}' updated."
                elif intent == "list":
                    # For listing, we might list all keys under the user's prefix or tenant_shared prefix
                    prefix = f"user:{google_user_id}:" if is_personal_data else "tenant_shared:"
                    keys = kv.listkeys(f"{prefix}*")
                    return f"Found keys: {', '.join(k.replace(prefix, '') for k in keys)}"
                else:
                    return "I'm not sure how to handle that request."
        except Exception as e:
            return f"An error occurred while processing your request: {e}"

    def _simulate_nlp(self, user_input: str, current_user_id: str):
        # This is a highly simplified simulation. Real NLP would be much more complex.
        user_input_lower = user_input.lower()
        
        if "save my" in user_input_lower:
            key_start = user_input_lower.find("save my") + len("save my")
            value_start = user_input_lower.find("as")
            if value_start != -1:
                key = user_input_lower[key_start:value_start].strip().replace(" ", "_")
                value = user_input[value_start + len("as"):].strip()
                return "save", key, value, True
        elif "what is the" in user_input_lower or "show me the" in user_input_lower:
            key_start = user_input_lower.find("the") + len("the")
            key = user_input_lower[key_start:].strip().replace(" ", "_")
            return "get", key, None, False # Assume shared for "the"
        elif "show me bob's tasks" in user_input_lower:
            # Example of unauthorized access detection
            return "unauthorized_access", None, None, False
        elif "delete my" in user_input_lower:
            key_start = user_input_lower.find("delete my") + len("delete my")
            key = user_input_lower[key_start:].strip().replace(" ", "_")
            return "delete", key, None, True
        elif "update my" in user_input_lower:
            key_start = user_input_lower.find("update my") + len("update my")
            value_start = user_input_lower.find("to")
            if value_start != -1:
                key = user_input_lower[key_start:value_start].strip().replace(" ", "_")
                value = user_input[value_start + len("to"):].strip()
                return "update", key, value, True
        elif "list my" in user_input_lower:
            key_start = user_input_lower.find("list my") + len("list my")
            key = user_input_lower[key_start:].strip().replace(" ", "_") # This might be a category
            return "list", key, None, True
        
        return "unknown", None, None, False

```

## 8. Future Considerations and Enhancements

-   **Advanced NLP:** Implement more sophisticated intent recognition, entity resolution, and context management using state-of-the-art LLMs.
-   **Role-Based Access Control (RBAC):** Integrate a more granular RBAC system for tenant-shared data, allowing administrators to define who can access/modify specific shared keys.
-   **Scalability:** Further optimize the backend with microservices architecture and asynchronous processing queues for high throughput.
-   **Error Handling & Resilience:** Implement robust retry mechanisms for `kycli` operations and provide clear, actionable feedback to users during failures.
-   **Audit Logging:** Enhance audit trails to capture all AI agent interactions and `kycli` operations, linking them to specific users and tenants for compliance.

This design provides a solid foundation for building the Bodhasya Mantra system, leveraging `kycli` for efficient and secure data management while offering a natural language interface.