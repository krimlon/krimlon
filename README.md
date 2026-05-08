# Option 3: Nitro API + Session Token - Detailed Explanation

This document explains how to use **NetScaler (Citrix ADC) Nitro API session tokens** for secure, automated backup operations.

---

## 1) What a Nitro API Session Token Is

When you authenticate to the Nitro API, NetScaler creates a server-side session and returns a session token (commonly represented as a cookie like `NITRO_AUTH_TOKEN`).

You then reuse that token for all subsequent API requests in the same session.

### Why this matters

- You avoid sending username/password with every request.
- You can execute multiple API actions in one authenticated context.
- You can centrally control session timeout and invalidation.

---

## 2) Authentication Flow (with Code Examples)

## 2.1 Login Request

The Nitro login endpoint creates a session:

```http
POST https://<NSIP>/nitro/v1/config/login
Content-Type: application/json

{
  "login": {
    "username": "nsadmin",
    "password": "<secret>"
  }
}
```

A successful response includes a session token cookie in headers.

## 2.2 Python Example: Create Session and Reuse Token

```python
import requests

NSIP = "https://adc.example.internal"
USERNAME = "nsadmin"
PASSWORD = "super-secret"

session = requests.Session()
session.verify = False  # Prefer proper CA validation in production
session.headers.update({"Content-Type": "application/json"})

# 1) Login
login_payload = {
    "login": {
        "username": USERNAME,
        "password": PASSWORD
    }
}
login_url = f"{NSIP}/nitro/v1/config/login"
login_resp = session.post(login_url, json=login_payload, timeout=30)
login_resp.raise_for_status()

# 2) Token is now stored in session cookies automatically
print("Session cookies:", session.cookies.get_dict())

# 3) Call another Nitro endpoint in same authenticated session
backup_check_url = f"{NSIP}/nitro/v1/config/systembackup"
check_resp = session.get(backup_check_url, timeout=30)
check_resp.raise_for_status()
print(check_resp.json())
```

> In `requests.Session()`, cookie/session handling is automatic after login.

---

## 3) Complete Backup Workflow (Login → Create Backup → Download → Upload to OCI → Logout)

The following workflow uses session-based auth end-to-end.

## 3.1 Step-by-step Logic

1. **Login** to Nitro API and obtain a session token.
2. **Create backup** via Nitro endpoint (`systembackup` resource).
3. **Download backup file** from NetScaler appliance (typically SFTP/SCP path).
4. **Upload backup** to OCI Object Storage via PAR URL (`PUT`).
5. **Logout** and invalidate the Nitro session.

## 3.2 Python End-to-End Skeleton

```python
import os
import requests
import paramiko

NSIP = "https://adc.example.internal"
NS_HOST = "adc.example.internal"
NS_USER = "nsbackup"
NS_PASS = "<ssh-password>"
OCI_PAR_URL = "https://objectstorage.../p/.../n/.../b/.../o/ns-backup.tgz"
LOCAL_BACKUP = "/tmp/ns_backup.tgz"
REMOTE_BACKUP = "/var/ns_sys_backup/ns_backup.tgz"

session = requests.Session()
session.verify = False
session.headers.update({"Content-Type": "application/json"})

try:
    # 1) LOGIN
    login_payload = {
        "login": {
            "username": "nsadmin",
            "password": "<nitro-password>"
        }
    }
    r = session.post(f"{NSIP}/nitro/v1/config/login", json=login_payload, timeout=30)
    r.raise_for_status()

    # 2) CREATE BACKUP
    backup_payload = {
        "systembackup": {
            "filename": "ns_backup",
            "level": "full",
            "comment": "Automated backup via Nitro session"
        }
    }
    b = session.post(f"{NSIP}/nitro/v1/config/systembackup?action=create", json=backup_payload, timeout=120)
    b.raise_for_status()

    # 3) DOWNLOAD BACKUP (SFTP)
    transport = paramiko.Transport((NS_HOST, 22))
    transport.connect(username=NS_USER, password=NS_PASS)
    sftp = paramiko.SFTPClient.from_transport(transport)
    sftp.get(REMOTE_BACKUP, LOCAL_BACKUP)
    sftp.close()
    transport.close()

    # 4) UPLOAD TO OCI (PAR URL)
    with open(LOCAL_BACKUP, "rb") as f:
        up = requests.put(OCI_PAR_URL, data=f, headers={"Content-Type": "application/octet-stream"}, timeout=300)
        up.raise_for_status()

finally:
    # 5) LOGOUT (always attempt)
    try:
        logout_payload = {"logout": {}}
        session.post(f"{NSIP}/nitro/v1/config/logout", json=logout_payload, timeout=20)
    except Exception:
        pass
    session.close()

print("Backup workflow completed.")
```

---

## 4) Session Token Lifecycle Diagram

```mermaid
sequenceDiagram
    participant Client as Backup Script
    participant ADC as NetScaler (Nitro API)
    participant SFTP as NetScaler File Service
    participant OCI as OCI Object Storage (PAR)

    Client->>ADC: POST /login (username/password)
    ADC-->>Client: 200 OK + session token cookie

    Client->>ADC: POST /systembackup?action=create (token)
    ADC-->>Client: Backup job created

    Client->>SFTP: Download generated backup file
    SFTP-->>Client: Backup file bytes

    Client->>OCI: PUT backup file via PAR URL
    OCI-->>Client: 200/201 success

    Client->>ADC: POST /logout (token)
    ADC-->>Client: Session invalidated
```

---

## 5) Advantages and Considerations

## 5.1 Advantages

- **Improved security posture**: credentials not repeatedly transmitted after login.
- **Operational efficiency**: one login supports a chain of API calls.
- **Cleaner automation design**: explicit auth boundary (`login`/`logout`).
- **Easier auditing**: session-based API interactions are easier to trace.

## 5.2 Considerations

- **Session timeout**: long-running jobs may require re-authentication handling.
- **Logout hygiene**: always call logout in `finally` blocks.
- **TLS validation**: do not disable certificate verification in production.
- **Token scope**: avoid sharing one session token across unrelated jobs.
- **Error handling**: retry logic should detect auth expiration (401/invalid session).

---

## 6) Comparison Table

| Approach | Auth Mechanism | Security | Operational Complexity | Best Use Case | Notes |
|---|---|---|---|---|---|
| Nitro API with Basic Auth per call | Username/password on each request | Lower (repeated credential exposure) | Low | Quick one-off scripts | Simplest, but less ideal for multi-step automation |
| **Nitro API with Session Token (this option)** | Login once, reuse session token cookie, logout | **High** | Medium | Multi-step automated workflows (backup, restore, config ops) | Strong balance of security + usability |
| SSH-only automation | SSH key/password to CLI/SFTP tools | Medium-High | Medium-High | Legacy workflows and file-centric operations | Useful, but less API-native |
| Nitro API with external secret manager + session token | Session auth plus vault-based secret retrieval | Very High | High | Enterprise-grade, centralized secret governance | Best for regulated/large environments |

---

## 7) Recommended Production Practices

- Use a dedicated least-privileged service account for Nitro API.
- Store credentials in a secret manager (not plain files).
- Enforce TLS with trusted CA certificates.
- Add structured logging for each workflow stage.
- Rotate credentials/session policies per security standards.
- Validate backup integrity after upload (hash, metadata, retention policy).

---

## 8) Summary

Using **NetScaler Nitro API + Session Token** is a robust pattern for automated backups:

- Authenticate once,
- perform all API actions in a single trusted session,
- transfer artifacts reliably,
- and cleanly terminate authentication context.

This provides a strong foundation for secure, scalable backup automation pipelines.
