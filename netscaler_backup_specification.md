# NetScaler Backup Automation - Complete Technical Specification

**Version:** 1.0  
**Date:** 2026-05-08  
**Classification:** Technical Implementation Specification  
**Purpose:** Serve as a complete, self-contained blueprint from which a developer or AI system can build the entire NetScaler backup automation solution without any additional context.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Technology Stack](#3-technology-stack)
4. [Configuration Structure](#4-configuration-structure)
5. [Complete Workflow Breakdown](#5-complete-workflow-breakdown)
6. [Detailed API Interactions](#6-detailed-api-interactions)
7. [Session Token Management](#7-session-token-management)
8. [File Operations](#8-file-operations)
9. [Security Considerations](#9-security-considerations)
10. [Multi-Deployment Logic](#10-multi-deployment-logic)
11. [Command-Line Interface](#11-command-line-interface)
12. [Error Handling Strategy](#12-error-handling-strategy)
13. [Logging System](#13-logging-system)
14. [Dependencies and Requirements](#14-dependencies-and-requirements)
15. [Expected Inputs and Outputs](#15-expected-inputs-and-outputs)
16. [Example Scenarios](#16-example-scenarios)
17. [Production Deployment Guide](#17-production-deployment-guide)

---

## 1. Executive Summary

### 1.1 What the System Does

This system is a Python-based command-line automation tool that performs full configuration backups of one or more Citrix NetScaler (Citrix ADC) appliances and uploads the resulting backup archives to Oracle Cloud Infrastructure (OCI) Object Storage for long-term retention and disaster recovery.

The script operates in a fully unattended mode suitable for cron-based scheduling, performing the following high-level operations for each configured NetScaler deployment:

1. **Authenticates** to the NetScaler appliance using the Citrix Nitro REST API to obtain a session token.
2. **Triggers a full system backup** on the appliance via the Nitro API, producing a `.tgz` archive containing the appliance's configuration, certificates, and other state data.
3. **Downloads the backup file** from the NetScaler appliance to the local machine running the script.
4. **Uploads the backup file** to an OCI Object Storage bucket using a Pre-Authenticated Request (PAR) URL, which requires no OCI SDK or credentials on the machine.
5. **Cleans up** local temporary files and gracefully logs out of the NetScaler session.

### 1.2 Why This System Exists

NetScaler appliances are critical infrastructure components that handle load balancing, SSL offloading, application firewalling, and traffic management. Loss of configuration (due to hardware failure, misconfiguration, or disaster) can result in extended outages. Manual backups are error-prone and rarely performed consistently. This automation ensures:

- **Consistency:** Backups occur on a predictable schedule without human intervention.
- **Offsite storage:** Backup files are stored in OCI Object Storage, geographically separated from the NetScaler appliances themselves.
- **Auditability:** Every backup operation is logged with timestamps, success/failure status, and error details.
- **Multi-appliance coverage:** A single script execution can back up an arbitrary number of NetScaler appliances defined in a single configuration file.
- **Credential flexibility:** A 4-tier credential resolution system supports environment variables, per-deployment config, global defaults, and interactive prompts, making the tool adaptable to various deployment environments.

### 1.3 Design Philosophy

- **Simplicity over complexity:** Uses only the Python `requests` library for HTTP operations and a PAR URL for OCI uploads, avoiding heavy SDKs.
- **Fail-safe isolation:** A failure in one deployment does not halt processing of subsequent deployments.
- **Security-conscious:** Credentials are never logged; HTTPS is used for all communications; session tokens are explicitly cleaned up.
- **Observable:** Comprehensive logging at multiple levels enables debugging without exposing sensitive data.

---

## 2. System Architecture Overview

### 2.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ORCHESTRATION HOST                          │
│                  (Linux server running the script)                  │
│                                                                     │
│  ┌─────────────┐   ┌──────────────────┐   ┌─────────────────────┐  │
│  │  config.yaml │──▶│  netscaler_      │──▶│  /tmp/ns_backups/   │  │
│  │  (YAML       │   │  backup.py       │   │  (temporary local   │  │
│  │  config file)│   │  (main script)   │   │  backup storage)    │  │
│  └─────────────┘   └──────┬───────────┘   └──────────┬──────────┘  │
│                           │                           │             │
│              ┌────────────┼───────────────────────────┼──────┐      │
│              │            │    For EACH deployment:   │      │      │
│              │            ▼                           ▼      │      │
│              │   ┌─────────────────┐   ┌─────────────────┐   │      │
│              │   │ 1. Login (POST) │   │ 5. Upload to    │   │      │
│              │   │ 2. Create bkp   │   │    OCI via PAR  │   │      │
│              │   │    (POST)       │   │    (PUT)        │   │      │
│              │   │ 3. Download bkp │   │ 6. Cleanup      │   │      │
│              │   │    (GET)        │   │    local file   │   │      │
│              │   │ 4. Logout (POST)│   │                 │   │      │
│              │   └────────┬────────┘   └────────┬────────┘   │      │
│              │            │                     │            │      │
│              └────────────┼─────────────────────┼────────────┘      │
│                           │                     │                   │
└───────────────────────────┼─────────────────────┼───────────────────┘
                            │                     │
              HTTPS (443)   │                     │   HTTPS (443)
              ──────────────┼──                   │   ──────────────
                            ▼                     ▼
              ┌──────────────────┐   ┌──────────────────────────────┐
              │   NetScaler ADC  │   │   OCI Object Storage         │
              │   Appliance(s)   │   │   (via PAR URL)              │
              │                  │   │                              │
              │  ┌────────────┐  │   │  ┌────────────────────────┐  │
              │  │ Nitro API  │  │   │  │  Backup Bucket         │  │
              │  │ /nitro/v1/ │  │   │  │  /<prefix>/            │  │
              │  │            │  │   │  │    <deployment>/       │  │
              │  │ Backup     │  │   │  │      <timestamp>.tgz  │  │
              │  │ stored at: │  │   │  └────────────────────────┘  │
              │  │ /var/      │  │   │                              │
              │  │ ns_sys_    │  │   └──────────────────────────────┘
              │  │ backup/    │  │
              │  └────────────┘  │
              └──────────────────┘
```

### 2.2 Component Descriptions

| Component | Description |
|---|---|
| **Orchestration Host** | The Linux server (physical, VM, or container) where the Python script executes. This is the control plane — it coordinates all operations but stores no persistent backup data. |
| **config.yaml** | A YAML configuration file defining all NetScaler deployments, credentials, OCI PAR URLs, and operational parameters. This is the single source of truth for the tool's behavior. |
| **netscaler_backup.py** | The main Python script. It parses CLI arguments, loads configuration, iterates through deployments, interacts with the Nitro API, manages file transfers, and handles errors/logging. |
| **Local Temp Directory** | A configurable directory (default: `/tmp/ns_backups/`) where backup `.tgz` files are temporarily stored between download from NetScaler and upload to OCI. Files are deleted after successful upload. |
| **NetScaler ADC Appliance** | One or more Citrix NetScaler (ADC) appliances exposing the Nitro REST API over HTTPS on port 443. Each appliance is an independent deployment target. |
| **OCI Object Storage** | Oracle Cloud Infrastructure's object storage service, accessed exclusively via Pre-Authenticated Request (PAR) URLs. No OCI SDK, config file, or API key is needed on the orchestration host. |

### 2.3 Data Flow Summary

```
config.yaml ──▶ Script reads configuration
                    │
                    ▼
            Script resolves credentials (4-tier)
                    │
                    ▼
            For each deployment (sequential):
                    │
                    ├──▶ HTTPS POST /nitro/v1/config/login ──▶ Session Token
                    │
                    ├──▶ HTTPS POST /nitro/v1/config/systembackup?action=create
                    │        └──▶ Backup created on NetScaler at /var/ns_sys_backup/
                    │
                    ├──▶ HTTPS GET /nitro/v1/config/systemfile (with args)
                    │        └──▶ Backup file content downloaded (base64 in JSON)
                    │        └──▶ OR: direct download via /rapi/download endpoint
                    │        └──▶ Written to local temp directory
                    │
                    ├──▶ HTTPS PUT <OCI_PAR_URL>/<object_name>
                    │        └──▶ Backup file uploaded to OCI bucket
                    │
                    ├──▶ HTTPS POST /nitro/v1/config/logout
                    │        └──▶ Session token invalidated
                    │
                    └──▶ Local temp file deleted
```

---

## 3. Technology Stack

### 3.1 Core Language

| Technology | Version | Rationale |
|---|---|---|
| **Python 3** | 3.8+ | Ubiquitous on Linux, excellent HTTP library support, YAML parsing, readable syntax. Python 3.8 is the minimum for `walrus operator` and other modern features, though the script should remain compatible with 3.6+ where possible. |

### 3.2 Python Libraries

| Library | PyPI Package | Purpose | Why This Library |
|---|---|---|---|
| **requests** | `requests` | All HTTP/HTTPS communication with NetScaler Nitro API and OCI PAR URLs | Industry-standard HTTP client. Handles sessions, cookies, TLS, redirects, streaming downloads, and multipart uploads. Far superior to `urllib3` for readability and maintainability. |
| **PyYAML** | `PyYAML` | Parsing the `config.yaml` configuration file | The de-facto YAML parser for Python. Human-readable config format superior to JSON or INI for nested structures. |
| **argparse** | (stdlib) | Command-line argument parsing | Built into Python stdlib. No external dependency needed. Provides `--help`, type checking, mutually exclusive groups. |
| **logging** | (stdlib) | Structured, leveled logging to console and file | Built into Python stdlib. Supports multiple handlers (console + file), formatters, log levels, and rotation. |
| **os / pathlib** | (stdlib) | File system operations (temp dirs, path construction, file deletion) | Standard library for cross-platform file operations. |
| **sys** | (stdlib) | Exit codes, stderr output | Standard library. |
| **datetime** | (stdlib) | Timestamp generation for backup filenames and log entries | Standard library. |
| **json** | (stdlib) | Encoding/decoding JSON payloads for Nitro API | Standard library. |
| **base64** | (stdlib) | Decoding base64-encoded file content returned by the Nitro `systemfile` API | Standard library. The Nitro API returns file content as base64 within a JSON response. |
| **getpass** | (stdlib) | Secure interactive password prompts (fallback tier 4) | Standard library. Reads passwords without echoing to terminal. |
| **socket** | (stdlib) | TCP connectivity checks before attempting API calls | Standard library. Used to verify the NetScaler is reachable on port 443 before wasting time on HTTP requests. |
| **hashlib** | (stdlib) | (Optional) Computing checksums of downloaded files for integrity verification | Standard library. |

### 3.3 Protocols and APIs

| Protocol/API | Usage | Details |
|---|---|---|
| **HTTPS (TLS 1.2+)** | All communications | Every HTTP request to both NetScaler and OCI uses HTTPS. TLS 1.2 is the minimum acceptable version. Certificate verification is configurable (enabled by default, disableable for self-signed NetScaler certs). |
| **Citrix Nitro REST API v1** | NetScaler interactions | RESTful API exposed on every NetScaler appliance at `https://<ip>/nitro/v1/`. Used for authentication (login/logout), backup creation, and file retrieval. JSON request/response format. |
| **OCI Object Storage REST API** | Backup file upload | Accessed exclusively via Pre-Authenticated Request (PAR) URLs. Only the HTTP `PUT` method is used, with the backup file as the request body. No OCI-specific headers, signatures, or SDKs required. |

### 3.4 Data Formats

| Format | Usage |
|---|---|
| **YAML** | Configuration file (`config.yaml`) |
| **JSON** | All Nitro API request/response payloads |
| **TGZ (tar.gz)** | NetScaler backup archive format. Contains configuration files, certificates, keys, and state data. |

---

## 4. Configuration Structure

### 4.1 Configuration File Location

The configuration file path is determined in the following order of precedence:

1. **CLI argument:** `--config /path/to/config.yaml`
2. **Environment variable:** `NETSCALER_BACKUP_CONFIG`
3. **Default location:** `./config.yaml` (current working directory)
4. **Fallback location:** `~/.netscaler_backup/config.yaml`

### 4.2 Complete Configuration File Schema

```yaml
# ==============================================================================
# NetScaler Backup Automation - Configuration File
# ==============================================================================

# ------------------------------------------------------------------------------
# Global Settings
# Applied to all deployments unless overridden at the deployment level.
# ------------------------------------------------------------------------------
global:
  # Default credentials used if not specified per-deployment and not in env vars.
  # These are Tier 3 in the 4-tier credential resolution system.
  default_username: "nsroot"
  default_password: "nsroot"

  # HTTPS/TLS settings
  verify_ssl: false              # Whether to verify NetScaler TLS certificates.
                                 # Set to false for self-signed certs (common in labs).
                                 # Set to true or a CA bundle path for production.

  # Timeout values (in seconds) for HTTP requests
  connect_timeout: 10            # Max seconds to wait for TCP connection.
  read_timeout: 300              # Max seconds to wait for HTTP response body.
                                 # Backup creation can take minutes on large configs.

  # Backup file settings
  backup_level: "full"           # "full" = full config backup (nsconfig, certs, etc.)
                                 # "basic" = basic config only (nsconfig)

  # Local temporary storage for downloaded backups
  temp_directory: "/tmp/ns_backups"   # Directory for temporary backup files.
                                       # Created automatically if it doesn't exist.
                                       # Files are deleted after successful OCI upload.

  # Filename template for backup archives.
  # Available placeholders:
  #   {deployment_name} - Name of the deployment from config
  #   {hostname}        - NetScaler management IP/hostname
  #   {date}            - Date in YYYY-MM-DD format
  #   {time}            - Time in HHMMSS format
  #   {timestamp}       - Full ISO timestamp YYYYMMDD_HHMMSS
  backup_filename_template: "{deployment_name}_{timestamp}_backup"

  # OCI Object Storage settings (global defaults, overridable per-deployment)
  oci:
    par_url: ""                  # Base PAR URL for the OCI bucket.
                                 # Example: https://objectstorage.us-phoenix-1.oraclecloud.com/p/<token>/n/<namespace>/b/<bucket>/o/
    upload_prefix: "netscaler-backups"   # Object name prefix within the bucket.
                                          # Final object path: <prefix>/<deployment_name>/<filename>.tgz

  # Retry settings for transient failures
  retry:
    max_attempts: 3              # Maximum number of retry attempts per operation.
    backoff_seconds: 5           # Initial delay between retries (doubles each attempt).

  # Logging configuration
  logging:
    level: "INFO"                # Minimum log level: DEBUG, INFO, WARNING, ERROR, CRITICAL
    log_file: "/var/log/netscaler_backup.log"   # Log file path. Empty string = no file logging.
    max_file_size_mb: 10         # Max size of a single log file before rotation.
    backup_count: 5              # Number of rotated log files to keep.
    console_output: true         # Whether to also log to stdout/stderr.
    log_format: "%(asctime)s [%(levelname)-8s] %(name)s: %(message)s"
    date_format: "%Y-%m-%d %H:%M:%S"

# ------------------------------------------------------------------------------
# Deployments
# Each entry represents one NetScaler appliance to be backed up.
# ------------------------------------------------------------------------------
deployments:
  # Deployment name: used in log messages, backup filenames, and OCI object paths.
  # Must be unique, alphanumeric with hyphens/underscores, no spaces.
  production-ns1:
    # Required: NetScaler management IP address or resolvable hostname.
    host: "10.1.1.100"

    # Optional: HTTPS port (default: 443)
    port: 443

    # Optional: Override global credentials for this specific deployment.
    # If omitted, the 4-tier credential resolution applies.
    username: "api_backup_user"
    password: "S3cur3P@ssw0rd!"

    # Optional: Override global OCI settings for this deployment.
    oci:
      par_url: "https://objectstorage.us-ashburn-1.oraclecloud.com/p/ABCDEF.../n/mynamespace/b/ns-backups/o/"
      upload_prefix: "prod"

    # Optional: Override global backup level.
    backup_level: "full"

    # Optional: Override global SSL verification for this deployment.
    verify_ssl: true

    # Optional: A human-readable description (logged, not functional).
    description: "Production NetScaler - Primary datacenter"

    # Optional: Whether this deployment is active. Set to false to skip.
    enabled: true

  staging-ns1:
    host: "10.2.1.100"
    description: "Staging NetScaler - QA environment"
    enabled: true
    # Uses global credentials and OCI settings (no overrides)

  lab-ns1:
    host: "192.168.1.50"
    description: "Lab NetScaler - Development"
    enabled: false   # Skipped during backup runs
    username: "nsroot"
    password: "nsroot"
```

### 4.3 Configuration Field Reference

| Field Path | Type | Required | Default | Description |
|---|---|---|---|---|
| `global.default_username` | string | No | `"nsroot"` | Fallback username for all deployments (Tier 3). |
| `global.default_password` | string | No | `"nsroot"` | Fallback password for all deployments (Tier 3). |
| `global.verify_ssl` | bool/string | No | `false` | `true` = verify certs using system CA store. `false` = skip verification. String = path to CA bundle file. |
| `global.connect_timeout` | int | No | `10` | TCP connection timeout in seconds. |
| `global.read_timeout` | int | No | `300` | HTTP response read timeout in seconds. |
| `global.backup_level` | string | No | `"full"` | Backup level: `"full"` or `"basic"`. |
| `global.temp_directory` | string | No | `"/tmp/ns_backups"` | Local directory for temporary backup file storage. |
| `global.backup_filename_template` | string | No | See above | Template for naming backup files. |
| `global.oci.par_url` | string | Yes* | `""` | OCI PAR URL. Required unless overridden in every deployment. |
| `global.oci.upload_prefix` | string | No | `"netscaler-backups"` | Object name prefix in OCI bucket. |
| `global.retry.max_attempts` | int | No | `3` | Max retry attempts for transient failures. |
| `global.retry.backoff_seconds` | int | No | `5` | Initial backoff delay between retries. |
| `global.logging.level` | string | No | `"INFO"` | Logging verbosity level. |
| `global.logging.log_file` | string | No | `"/var/log/netscaler_backup.log"` | File path for log output. |
| `global.logging.max_file_size_mb` | int | No | `10` | Max log file size before rotation. |
| `global.logging.backup_count` | int | No | `5` | Number of rotated log files to retain. |
| `global.logging.console_output` | bool | No | `true` | Also print logs to stdout. |
| `deployments.<name>.host` | string | **Yes** | — | NetScaler management IP or FQDN. |
| `deployments.<name>.port` | int | No | `443` | HTTPS port for Nitro API. |
| `deployments.<name>.username` | string | No | — | Per-deployment username (Tier 2). |
| `deployments.<name>.password` | string | No | — | Per-deployment password (Tier 2). |
| `deployments.<name>.oci.par_url` | string | No | — | Per-deployment PAR URL override. |
| `deployments.<name>.oci.upload_prefix` | string | No | — | Per-deployment upload prefix override. |
| `deployments.<name>.backup_level` | string | No | — | Per-deployment backup level override. |
| `deployments.<name>.verify_ssl` | bool/string | No | — | Per-deployment SSL verification override. |
| `deployments.<name>.description` | string | No | `""` | Human-readable description (logged only). |
| `deployments.<name>.enabled` | bool | No | `true` | Set to `false` to skip this deployment. |

### 4.4 Configuration Validation Rules

The script validates the configuration at startup and fails fast with clear error messages if any rule is violated:

1. **`deployments` must exist** and contain at least one entry.
2. **Each deployment must have a `host`** field that is a non-empty string.
3. **A PAR URL must be resolvable** for every enabled deployment (either globally or per-deployment).
4. **`backup_level`** must be one of: `"full"`, `"basic"`.
5. **`logging.level`** must be one of: `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"`, `"CRITICAL"`.
6. **Deployment names** must be unique and contain only `[a-zA-Z0-9_-]`.
7. **Timeout values** must be positive integers.
8. **Port** must be an integer between 1 and 65535.
9. If `verify_ssl` is a string, the path must exist and be readable.

---

## 5. Complete Workflow Breakdown

### 5.0 Lifecycle Overview

```
START
  │
  ▼
[Parse CLI arguments] ──▶ --all, --deployment <name>, --list, --config <path>
  │
  ▼
[Initialize logging system]
  │
  ▼
[Load config.yaml]
  │
  ▼
[Validate configuration] ──▶ FAIL? ──▶ Log error, exit(2)
  │
  ▼
[Resolve deployment list] ──▶ --list? ──▶ Print deployments, exit(0)
  │
  ▼
[Create temp directory if needed]
  │
  ▼
[Initialize results tracker]
  │
  ▼
┌──────── FOR EACH enabled deployment ────────┐
│                                               │
│  [Resolve credentials (4-tier)]               │
│  [TCP connectivity check]                     │
│  [Nitro API login ──▶ session token]          │
│  [Create backup via Nitro API]                │
│  [Download backup file from NetScaler]        │
│  [Upload backup file to OCI via PAR URL]      │
│  [Delete local temporary file]                │
│  [Nitro API logout]                           │
│  [Record result (success/failure)]            │
│                                               │
└───────────────────────────────────────────────┘
  │
  ▼
[Print summary report]
  │
  ▼
[Exit with appropriate code]
  │
  ▼
END
```

### 5.1 Startup and Initialization

**Step 5.1.1: Script Entry Point**

The script is invoked from the command line:

```bash
python3 netscaler_backup.py --all
python3 netscaler_backup.py --deployment production-ns1
python3 netscaler_backup.py --list
python3 netscaler_backup.py --config /etc/ns_backup/config.yaml --all
```

The `main()` function is the entry point, called via the standard `if __name__ == "__main__":` guard.

**Step 5.1.2: Argument Parsing**

The `argparse.ArgumentParser` is configured with the following arguments:

```
--all              Back up all enabled deployments
--deployment NAME  Back up a specific deployment by name
--list             List all configured deployments and exit
--config PATH      Path to the configuration file
--verbose          Enable DEBUG-level logging (overrides config)
--dry-run          Simulate all operations without making changes
```

The `--all` and `--deployment` arguments are mutually exclusive. At least one of `--all`, `--deployment`, or `--list` must be provided.

**Step 5.1.3: Logging Initialization**

Before loading the configuration file, a basic console logger is set up with `INFO` level. After configuration is loaded, the logging system is reconfigured according to the `global.logging` settings (see Section 13).

### 5.2 Configuration Loading and Validation

**Step 5.2.1: Locate Configuration File**

The script searches for the configuration file using the precedence order defined in Section 4.1.

**Step 5.2.2: Parse YAML**

```python
with open(config_path, 'r') as f:
    config = yaml.safe_load(f)
```

`yaml.safe_load()` is used (never `yaml.load()`) to prevent arbitrary code execution from malicious YAML files.

**Step 5.2.3: Validate Configuration**

The `validate_config(config)` function performs all checks listed in Section 4.4. On failure, it raises a `ConfigurationError` with a descriptive message, which is caught by `main()`, logged, and causes `exit(2)`.

**Step 5.2.4: Merge Defaults**

For each deployment, missing fields are filled from `global` settings. This is a shallow merge where deployment-level values take precedence:

```python
def resolve_deployment_config(deployment_config, global_config):
    """Merge deployment config with global defaults. Deployment values win."""
    merged = {}
    merged['host'] = deployment_config['host']
    merged['port'] = deployment_config.get('port', global_config.get('port', 443))
    merged['verify_ssl'] = deployment_config.get('verify_ssl', global_config.get('verify_ssl', False))
    merged['backup_level'] = deployment_config.get('backup_level', global_config.get('backup_level', 'full'))
    # ... and so on for all fields
    
    # OCI settings: deployment overrides global
    merged_oci = {}
    global_oci = global_config.get('oci', {})
    deploy_oci = deployment_config.get('oci', {})
    merged_oci['par_url'] = deploy_oci.get('par_url', global_oci.get('par_url', ''))
    merged_oci['upload_prefix'] = deploy_oci.get('upload_prefix', global_oci.get('upload_prefix', 'netscaler-backups'))
    merged['oci'] = merged_oci
    
    return merged
```

### 5.3 Deployment Selection Logic

Based on the CLI arguments:

| Argument | Behavior |
|---|---|
| `--all` | Select all deployments where `enabled` is `true` (or not set, since default is `true`). |
| `--deployment <name>` | Select only the deployment with the matching name. If the deployment exists but has `enabled: false`, it is **still processed** (explicit selection overrides `enabled` flag). If the deployment does not exist in the config, the script logs an error and exits with code 2. |
| `--list` | Print a formatted table of all deployments (name, host, enabled status, description) and exit with code 0. No backup operations are performed. |

### 5.4 Credential Resolution (4-Tier System)

For each deployment, the username and password are resolved independently through a 4-tier fallback system. The first tier that provides a non-empty value wins.

```
Tier 1 (Highest Priority): Environment Variables
    NETSCALER_<DEPLOYMENT_NAME>_USERNAME
    NETSCALER_<DEPLOYMENT_NAME>_PASSWORD
    
    The deployment name is uppercased, and hyphens are replaced with underscores.
    Example: deployment "production-ns1" checks:
        NETSCALER_PRODUCTION_NS1_USERNAME
        NETSCALER_PRODUCTION_NS1_PASSWORD

Tier 2: Per-Deployment Configuration
    deployments.<name>.username
    deployments.<name>.password

Tier 3: Global Default Configuration
    global.default_username
    global.default_password

Tier 4 (Lowest Priority): Interactive Prompt
    Uses getpass.getpass() to prompt the user.
    Only triggers if running in an interactive terminal (sys.stdin.isatty()).
    If not interactive (e.g., cron), the script fails with a clear error message.
```

**Implementation pseudocode:**

```python
def resolve_credentials(deployment_name, deployment_config, global_config):
    env_prefix = f"NETSCALER_{deployment_name.upper().replace('-', '_')}"
    
    # Tier 1: Environment variables
    username = os.environ.get(f"{env_prefix}_USERNAME")
    password = os.environ.get(f"{env_prefix}_PASSWORD")
    
    # Tier 2: Per-deployment config
    if not username:
        username = deployment_config.get('username')
    if not password:
        password = deployment_config.get('password')
    
    # Tier 3: Global defaults
    if not username:
        username = global_config.get('default_username')
    if not password:
        password = global_config.get('default_password')
    
    # Tier 4: Interactive prompt
    if not username:
        if sys.stdin.isatty():
            username = input(f"Enter username for {deployment_name}: ")
        else:
            raise CredentialError(f"No username found for {deployment_name}")
    if not password:
        if sys.stdin.isatty():
            password = getpass.getpass(f"Enter password for {deployment_name}: ")
        else:
            raise CredentialError(f"No password found for {deployment_name}")
    
    return username, password
```

### 5.5 Per-Deployment Processing

The following steps occur **for each selected deployment**, sequentially:

#### 5.5a - NetScaler Connectivity Check

**Purpose:** Verify that the NetScaler appliance is reachable on the network before attempting API calls. This provides a fast failure with a clear error message instead of a slow HTTP timeout.

**Implementation:**

```python
def check_connectivity(host, port, timeout=5):
    """
    Attempt a raw TCP connection to the NetScaler management interface.
    Returns True if the port is open, False otherwise.
    """
    try:
        sock = socket.create_connection((host, port), timeout=timeout)
        sock.close()
        return True
    except (socket.timeout, socket.error, OSError) as e:
        return False
```

**Behavior on failure:** Log a WARNING-level message indicating the host is unreachable, record the deployment as failed, and continue to the next deployment (do NOT abort the entire run).

#### 5.5b - Nitro API Authentication (Session Token Acquisition)

**Purpose:** Obtain a `NITRO_AUTH_TOKEN` session cookie that authenticates all subsequent API calls for this deployment.

**API Call Details:** (See Section 6.1 for full specification)

```
POST https://<host>:<port>/nitro/v1/config/login
Content-Type: application/json

{
    "login": {
        "username": "<resolved_username>",
        "password": "<resolved_password>",
        "timeout": 900
    }
}
```

**On success:** Extract the `NITRO_AUTH_TOKEN` from the `Set-Cookie` response header and/or the response body JSON. Store it in a variable for this deployment's lifetime.

**Session timeout:** The `timeout` field is set to 900 seconds (15 minutes) to provide ample time for the backup creation and download process. The default NetScaler session timeout is 900 seconds (15 minutes) when no explicit timeout is specified.

**On failure:** Log the error (including HTTP status code but NOT the password), mark the deployment as failed, skip to the next deployment.

#### 5.5c - Backup Creation via Nitro API

**Purpose:** Instruct the NetScaler to create a full system backup archive.

**API Call Details:** (See Section 6.2 for full specification)

```
POST https://<host>:<port>/nitro/v1/config/systembackup?action=create
Content-Type: application/json
Cookie: NITRO_AUTH_TOKEN=<token>

{
    "systembackup": {
        "filename": "<generated_filename>",
        "level": "full",
        "comment": "Automated backup by netscaler_backup.py"
    }
}
```

**Filename generation:** The backup filename is generated from the `backup_filename_template` in the config:

```python
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
filename = template.format(
    deployment_name=deployment_name,
    hostname=host,
    date=datetime.now().strftime("%Y-%m-%d"),
    time=datetime.now().strftime("%H%M%S"),
    timestamp=timestamp
)
```

**On success:** The NetScaler creates a `.tgz` file at `/var/ns_sys_backup/<filename>.tgz`. The response confirms the operation with `errorcode: 0`.

**Important timing note:** Backup creation is synchronous from the API perspective — the HTTP response is not returned until the backup archive is fully created. For large configurations with many certificates, this can take 30-120 seconds. This is why the `read_timeout` is set to 300 seconds.

#### 5.5d - Backup File Download via HTTPS

**Purpose:** Transfer the backup `.tgz` file from the NetScaler appliance to the local orchestration host.

There are two methods for downloading backup files, and the script should attempt them in order:

**Method 1: Nitro API `systemfile` endpoint (preferred for files < 32 MB)**

```
GET https://<host>:<port>/nitro/v1/config/systemfile/<filename>.tgz
    ?args=filelocation:%2Fvar%2Fns_sys_backup
Content-Type: application/json
Cookie: NITRO_AUTH_TOKEN=<token>
```

The Nitro API returns the file content as a base64-encoded string inside a JSON response:

```json
{
    "errorcode": 0,
    "message": "Done",
    "systemfile": [
        {
            "filename": "backup_file.tgz",
            "filelocation": "/var/ns_sys_backup",
            "filecontent": "<base64-encoded content>",
            "fileencoding": "BASE64"
        }
    ]
}
```

The script decodes the base64 content and writes it to the local temp directory.

**Limitation:** As of NetScaler firmware 13.1.56.x and later, the `systemfile` endpoint enforces a **32 MB file size limit**. Backup files exceeding this size will fail with an error: `"File too large [Use other method to download the file]"`.

**Method 2: Direct HTTPS download via `/rapi/download` (fallback for large files)**

If Method 1 fails due to file size limits, the script falls back to:

```
GET https://<host>:<port>/rapi/download?filter=file:/var/ns_sys_backup/<filename>.tgz
Cookie: NITRO_AUTH_TOKEN=<token>
```

This endpoint streams the raw binary file content directly, with no base64 encoding or JSON wrapping. The script uses `requests` streaming mode:

```python
response = session.get(download_url, stream=True)
with open(local_path, 'wb') as f:
    for chunk in response.iter_content(chunk_size=8192):
        f.write(chunk)
```

**On success:** The backup file is written to `<temp_directory>/<filename>.tgz`.

**On failure:** Log the error, attempt cleanup (logout), mark deployment as failed, continue.

#### 5.5e - OCI Upload Using PAR URL

**Purpose:** Transfer the backup file from the local orchestration host to OCI Object Storage for long-term retention.

**PAR URL construction:**

```python
# Base PAR URL from config (ends with /o/ for bucket-level PAR)
base_par_url = deployment_oci_config['par_url']

# Object name includes prefix and deployment organization
object_name = f"{upload_prefix}/{deployment_name}/{filename}.tgz"

# Full upload URL
upload_url = f"{base_par_url.rstrip('/')}/{object_name}"
```

**Upload request:**

```
PUT https://objectstorage.<region>.oraclecloud.com/p/<par_token>/n/<namespace>/b/<bucket>/o/<prefix>/<deployment>/<filename>.tgz
Content-Type: application/octet-stream

<raw binary file content>
```

**Implementation:**

```python
with open(local_file_path, 'rb') as f:
    response = requests.put(
        upload_url,
        data=f,
        headers={'Content-Type': 'application/octet-stream'},
        timeout=(connect_timeout, read_timeout)
    )
```

**On success:** HTTP 200 response. The file is now stored in OCI Object Storage.

**On failure:** Log the error, do NOT delete the local file (preserve it for manual upload), mark deployment as failed.

#### 5.5f - Cleanup and Session Logout

**Cleanup steps (in order):**

1. **Delete local temporary file:** Only if OCI upload was successful.
   ```python
   if upload_successful:
       os.remove(local_file_path)
       logger.info(f"Deleted local temp file: {local_file_path}")
   else:
       logger.warning(f"Preserved local file due to upload failure: {local_file_path}")
   ```

2. **Delete backup from NetScaler** (optional, configurable): To save storage on the appliance, the backup file can be deleted from `/var/ns_sys_backup/` after successful download. This is done via:
   ```
   DELETE https://<host>:<port>/nitro/v1/config/systembackup/<filename>
   Cookie: NITRO_AUTH_TOKEN=<token>
   ```

3. **Logout from Nitro API session:**
   ```
   POST https://<host>:<port>/nitro/v1/config/logout
   Content-Type: application/json
   Cookie: NITRO_AUTH_TOKEN=<token>
   
   {"logout": {}}
   ```
   This invalidates the session token immediately rather than waiting for timeout.

**The logout is performed in a `finally` block** to ensure it executes even if earlier steps fail. If the logout itself fails (e.g., network issue), the failure is logged as WARNING but does not affect the overall deployment status — the session will expire naturally.

### 5.6 Error Handling and Recovery

See Section 12 for the comprehensive error handling strategy. At the workflow level:

- Each deployment is wrapped in a `try/except` block.
- Failures in one deployment do NOT prevent processing of subsequent deployments.
- A results list tracks the outcome (success/failure + error message) for each deployment.
- The summary report is printed at the end regardless of individual failures.

### 5.7 Summary Report and Exit

After all deployments are processed, the script prints a summary:

```
============================================================
  NETSCALER BACKUP SUMMARY
============================================================
  Deployment             | Status    | Duration | Details
  -----------------------+-----------+----------+-----------
  production-ns1         | SUCCESS   | 2m 14s   | Uploaded to OCI
  staging-ns1            | SUCCESS   | 1m 47s   | Uploaded to OCI
  lab-ns1                | SKIPPED   | -        | Disabled in config
============================================================
  Total: 2 succeeded, 0 failed, 1 skipped
============================================================
```

---

## 6. Detailed API Interactions

### 6.1 Nitro API: Login (Session Token Acquisition)

| Field | Value |
|---|---|
| **Endpoint** | `POST https://<host>:<port>/nitro/v1/config/login` |
| **Purpose** | Authenticate and obtain a session token |
| **Content-Type** | `application/json` |
| **Authentication** | None (this IS the authentication request) |

**Request Payload:**

```json
{
    "login": {
        "username": "api_backup_user",
        "password": "S3cur3P@ssw0rd!",
        "timeout": 900
    }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | NetScaler user account |
| `password` | string | Yes | Account password |
| `timeout` | integer | No | Session timeout in seconds. Default: 900 (15 min). Max: 86400 (24 hr). |

**Successful Response (HTTP 201 Created):**

```
HTTP/1.1 201 Created
Set-Cookie: NITRO_AUTH_TOKEN=##A1B2C3D4E5F6G7H8I9J0K1L2M3N4; path=/nitro/v1
Content-Type: application/json

{
    "errorcode": 0,
    "message": "Done",
    "severity": "NONE",
    "sessionid": "##A1B2C3D4E5F6G7H8I9J0K1L2M3N4"
}
```

**Error Responses:**

| HTTP Status | Error Code | Meaning |
|---|---|---|
| 401 | 354 | Invalid credentials (wrong username or password) |
| 503 | — | NetScaler system busy or not ready |
| Connection refused | — | Nitro API not running or port blocked |

### 6.2 Nitro API: Create System Backup

| Field | Value |
|---|---|
| **Endpoint** | `POST https://<host>:<port>/nitro/v1/config/systembackup?action=create` |
| **Purpose** | Trigger creation of a backup archive on the NetScaler |
| **Content-Type** | `application/json` |
| **Authentication** | `Cookie: NITRO_AUTH_TOKEN=<token>` |

**Request Payload:**

```json
{
    "systembackup": {
        "filename": "production-ns1_20260508_140000_backup",
        "level": "full",
        "comment": "Automated backup - 2026-05-08 14:00:00"
    }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `filename` | string | Yes | Backup file name (without `.tgz` extension). Max 64 chars. |
| `level` | string | Yes | `"full"` = complete backup (nsconfig, certs, keys, licenses, etc.). `"basic"` = minimal config only. |
| `comment` | string | No | Descriptive comment stored with the backup. Max 256 chars. |

**Successful Response (HTTP 200 OK):**

```json
{
    "errorcode": 0,
    "message": "Done",
    "severity": "NONE"
}
```

The backup file is created at `/var/ns_sys_backup/<filename>.tgz` on the NetScaler appliance.

**What the backup contains (full level):**

| Contents | Path on NetScaler |
|---|---|
| Running configuration | `/nsconfig/ns.conf` |
| SSL certificates and keys | `/nsconfig/ssl/` |
| License files | `/nsconfig/license/` |
| DNS records | `/nsconfig/dns/` |
| HTML error pages | `/nsconfig/monitors/` |
| Bookmarks | `/nsconfig/nsbookmark/` |
| Miscellaneous config | Various `/nsconfig/` subdirectories |

**Error Responses:**

| HTTP Status | Error Code | Meaning |
|---|---|---|
| 200 | non-zero errorcode | Backup creation failed (e.g., disk full, permission denied) |
| 409 | — | Backup with this filename already exists |
| 401 | 444 | Session expired or invalid token |

### 6.3 Nitro API: Download Backup File (Method 1 - systemfile)

| Field | Value |
|---|---|
| **Endpoint** | `GET https://<host>:<port>/nitro/v1/config/systemfile/<filename>.tgz?args=filelocation:%2Fvar%2Fns_sys_backup` |
| **Purpose** | Retrieve the backup file content via the Nitro API |
| **Content-Type** | `application/json` |
| **Authentication** | `Cookie: NITRO_AUTH_TOKEN=<token>` |

**Request:** No body. The filename and location are encoded in the URL.

Note: The `filelocation` parameter value `/var/ns_sys_backup` must be URL-encoded as `%2Fvar%2Fns_sys_backup`.

**Successful Response (HTTP 200 OK):**

```json
{
    "errorcode": 0,
    "message": "Done",
    "systemfile": [
        {
            "filename": "production-ns1_20260508_140000_backup.tgz",
            "filelocation": "/var/ns_sys_backup",
            "filecontent": "H4sIAAAAAAAAA+3dB3hU1boG4DWhB... <very long base64 string>",
            "fileencoding": "BASE64"
        }
    ]
}
```

The `filecontent` field contains the entire file encoded as a base64 string. The script must decode it:

```python
import base64
file_bytes = base64.b64decode(response_json['systemfile'][0]['filecontent'])
with open(local_path, 'wb') as f:
    f.write(file_bytes)
```

**Error Responses:**

| HTTP Status | Error Code | Message | Meaning |
|---|---|---|---|
| 200 | non-zero | `"File too large [Use other method to download the file]"` | File exceeds 32 MB limit (NetScaler 13.1.56.x+) |
| 404 | — | — | File not found at specified location |
| 401 | 444 | — | Session expired |

### 6.4 Nitro API: Download Backup File (Method 2 - rapi/download)

| Field | Value |
|---|---|
| **Endpoint** | `GET https://<host>:<port>/rapi/download?filter=file:/var/ns_sys_backup/<filename>.tgz` |
| **Purpose** | Stream-download the backup file as raw binary |
| **Content-Type** | — (response is `application/octet-stream`) |
| **Authentication** | `Cookie: NITRO_AUTH_TOKEN=<token>` |

**Request:** No body.

**Successful Response (HTTP 200 OK):**

```
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="<filename>.tgz"
Content-Length: <file_size_bytes>

<raw binary TGZ data>
```

The script reads this in streaming mode to avoid loading the entire file into memory:

```python
response = session.get(url, stream=True, verify=verify_ssl)
response.raise_for_status()
with open(local_path, 'wb') as f:
    for chunk in response.iter_content(chunk_size=65536):
        if chunk:
            f.write(chunk)
```

### 6.5 Nitro API: Delete Backup from NetScaler (Optional Cleanup)

| Field | Value |
|---|---|
| **Endpoint** | `DELETE https://<host>:<port>/nitro/v1/config/systembackup/<filename>` |
| **Purpose** | Remove the backup file from the NetScaler to free disk space |
| **Content-Type** | `application/json` |
| **Authentication** | `Cookie: NITRO_AUTH_TOKEN=<token>` |

**Successful Response (HTTP 200 OK):**

```json
{
    "errorcode": 0,
    "message": "Done",
    "severity": "NONE"
}
```

### 6.6 Nitro API: Logout

| Field | Value |
|---|---|
| **Endpoint** | `POST https://<host>:<port>/nitro/v1/config/logout` |
| **Purpose** | Invalidate the session token |
| **Content-Type** | `application/json` |
| **Authentication** | `Cookie: NITRO_AUTH_TOKEN=<token>` |

**Request Payload:**

```json
{
    "logout": {}
}
```

**Successful Response (HTTP 201 Created):**

```json
{
    "errorcode": 0,
    "message": "Done",
    "severity": "NONE"
}
```

### 6.7 OCI Object Storage: Upload via PAR URL

| Field | Value |
|---|---|
| **Endpoint** | `PUT <par_url>/<prefix>/<deployment_name>/<filename>.tgz` |
| **Purpose** | Upload backup file to OCI Object Storage |
| **Content-Type** | `application/octet-stream` |
| **Authentication** | None (the PAR URL itself contains the authentication token) |

**Example Full URL:**

```
PUT https://objectstorage.us-ashburn-1.oraclecloud.com/p/ABCDEF123456789.../n/mynamespace/b/ns-backups/o/prod/production-ns1/production-ns1_20260508_140000_backup.tgz
```

**Request Body:** Raw binary content of the `.tgz` file.

**Successful Response:** HTTP 200 OK (empty body or minimal JSON).

**Error Responses:**

| HTTP Status | Meaning |
|---|---|
| 401 | PAR has expired or been revoked |
| 404 | PAR URL is malformed or bucket no longer exists |
| 413 | File exceeds maximum allowed size |
| 503 | OCI service temporarily unavailable |

---

## 7. Session Token Management

### 7.1 Token Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                     TOKEN LIFECYCLE                          │
│                                                              │
│  1. CREATION        POST /nitro/v1/config/login              │
│     └──▶ Server returns NITRO_AUTH_TOKEN in:                 │
│          • Set-Cookie header                                 │
│          • Response body as "sessionid"                      │
│                                                              │
│  2. STORAGE         Held in memory as a Python string        │
│     └──▶ Also stored in requests.Session cookie jar          │
│          for automatic inclusion in subsequent requests      │
│                                                              │
│  3. USAGE           Included in every API request via:       │
│     └──▶ Cookie: NITRO_AUTH_TOKEN=<token>                    │
│          (automatically by requests.Session)                 │
│                                                              │
│  4. TIMEOUT         Token expires after `timeout` seconds    │
│     └──▶ Default: 900 seconds (15 minutes)                   │
│     └──▶ After expiry: API calls return errorcode 444        │
│                                                              │
│  5. DESTRUCTION     POST /nitro/v1/config/logout             │
│     └──▶ Server-side: session record deleted                 │
│     └──▶ Client-side: variable/cookie cleared                │
│                                                              │
│  6. CLEANUP         In finally block:                        │
│     └──▶ If logout fails, token expires naturally            │
│     └──▶ Python variable goes out of scope                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 Token Extraction from Login Response

The login response provides the token in two places for redundancy:

```python
def extract_session_token(response):
    """Extract NITRO_AUTH_TOKEN from the login response."""
    
    # Method 1: From response body (preferred - explicit)
    body = response.json()
    if body.get('sessionid'):
        return body['sessionid']
    
    # Method 2: From Set-Cookie header (fallback)
    token = response.cookies.get('NITRO_AUTH_TOKEN')
    if token:
        return token
    
    raise AuthenticationError("No session token in login response")
```

### 7.3 Token Passing in Subsequent Requests

The recommended approach is to use a `requests.Session` object, which automatically manages cookies:

```python
session = requests.Session()
session.verify = verify_ssl

# Login sets the cookie automatically
login_response = session.post(login_url, json=login_payload)

# Subsequent requests automatically include the cookie
backup_response = session.post(backup_url, json=backup_payload)
# Cookie header is: Cookie: NITRO_AUTH_TOKEN=##A1B2C3D4E5F6G7H8I9J0K1L2M3N4
```

### 7.4 Token Timeout Handling

If the backup creation or download takes longer than the session timeout, the script receives a `401` or an error with code `444`. The script handles this by:

1. Detecting the session expiration error.
2. Logging a WARNING message.
3. Attempting to re-authenticate (login again).
4. Retrying the failed operation with the new token.
5. If re-authentication fails, marking the deployment as failed.

```python
def handle_session_expiry(session, deployment_config):
    """Re-authenticate if session has expired."""
    logger.warning("Session expired, attempting re-authentication...")
    try:
        new_token = nitro_login(session, deployment_config)
        logger.info("Re-authentication successful")
        return new_token
    except Exception as e:
        logger.error(f"Re-authentication failed: {e}")
        raise
```

### 7.5 Cleanup Guarantee

The session logout is wrapped in a `finally` block to ensure execution regardless of success or failure:

```python
session_token = None
try:
    session_token = nitro_login(session, config)
    create_backup(session, config)
    download_backup(session, config)
    upload_to_oci(config)
finally:
    if session_token:
        try:
            nitro_logout(session, config)
        except Exception as e:
            logger.warning(f"Logout failed (session will expire): {e}")
```

---

## 8. File Operations

### 8.1 Backup File Location on NetScaler

| Item | Value |
|---|---|
| **Directory** | `/var/ns_sys_backup/` |
| **File format** | `.tgz` (gzip-compressed tar archive) |
| **Naming** | `<filename_from_api_call>.tgz` |
| **Typical size** | 5 MB - 200 MB (depends on config complexity, number of certs) |
| **Max observed size** | ~500 MB for very large enterprise configurations |
| **Retention** | Files persist on NetScaler until explicitly deleted |

### 8.2 Download Strategy

The script implements a two-phase download strategy:

```
┌─────────────────────────────────────────────────┐
│              DOWNLOAD DECISION TREE               │
│                                                   │
│  Attempt Method 1: systemfile API (base64/JSON)  │
│      │                                           │
│      ├── Success? ──▶ Decode base64, write file  │
│      │                                           │
│      └── Failure?                                │
│           │                                      │
│           ├── "File too large" error?            │
│           │    └── YES ──▶ Try Method 2          │
│           │                                      │
│           └── Other error?                       │
│                └── Log error, mark failed        │
│                                                   │
│  Attempt Method 2: /rapi/download (streaming)    │
│      │                                           │
│      ├── Success? ──▶ Stream chunks to file      │
│      │                                           │
│      └── Failure? ──▶ Log error, mark failed     │
│                                                   │
└─────────────────────────────────────────────────┘
```

**Method 1 (systemfile API - base64 in JSON):**

- **Pros:** Standard Nitro API, well-documented, works across versions.
- **Cons:** Entire file must fit in memory (as base64, which is ~33% larger than raw), subject to 32 MB limit on newer firmware, high memory usage.
- **Memory requirement:** ~1.33x the file size for the base64 string, plus ~1x for the decoded bytes.

**Method 2 (/rapi/download - streaming):**

- **Pros:** No size limit, low memory usage (streams in chunks), faster for large files.
- **Cons:** Undocumented endpoint, may not be available on all firmware versions.
- **Memory requirement:** Only the chunk size (64 KB default) at any time.

### 8.3 Local Temporary Storage

```python
import os
import tempfile

def prepare_temp_directory(config):
    """Create the temporary directory if it doesn't exist."""
    temp_dir = config.get('temp_directory', '/tmp/ns_backups')
    os.makedirs(temp_dir, mode=0o700, exist_ok=True)  # rwx------
    return temp_dir
```

**Directory permissions:** `0o700` (owner read/write/execute only). This prevents other users on the system from reading backup files that may contain sensitive configuration data.

**File path construction:**

```python
local_filename = f"{backup_filename}.tgz"
local_path = os.path.join(temp_dir, local_filename)
```

### 8.4 Upload to OCI Object Storage

```python
def upload_to_oci(local_path, par_url, object_name, timeout):
    """Upload a local file to OCI Object Storage via PAR URL."""
    
    upload_url = f"{par_url.rstrip('/')}/{object_name}"
    file_size = os.path.getsize(local_path)
    
    logger.info(f"Uploading {local_path} ({file_size} bytes) to OCI...")
    logger.debug(f"Upload URL (redacted PAR token): {redact_par_url(upload_url)}")
    
    with open(local_path, 'rb') as f:
        response = requests.put(
            upload_url,
            data=f,
            headers={
                'Content-Type': 'application/octet-stream',
                'Content-Length': str(file_size)
            },
            timeout=timeout
        )
    
    response.raise_for_status()
    logger.info(f"Upload successful: {object_name}")
    return True
```

### 8.5 Cleanup Procedures

| Step | Condition | Action |
|---|---|---|
| Delete local temp file | OCI upload succeeded | `os.remove(local_path)` |
| Preserve local temp file | OCI upload failed | Log warning with file path |
| Delete backup from NetScaler | Configurable flag `cleanup_netscaler: true` | `DELETE /nitro/v1/config/systembackup/<filename>` |
| Preserve backup on NetScaler | Default behavior | No action (backup remains) |

---

## 9. Security Considerations

### 9.1 Credential Management

| Aspect | Implementation |
|---|---|
| **Storage in config file** | Passwords stored in plaintext in YAML. File should have permissions `0o600` (owner read/write only). |
| **Environment variables** | Tier 1 credential source. More secure than config file for CI/CD pipelines and container environments. |
| **Logging** | Passwords and session tokens are NEVER logged. All logging functions sanitize output. |
| **Memory** | Credentials are held in Python string variables. They are not explicitly zeroed after use (Python limitation), but go out of scope and are garbage-collected. |
| **Transmission** | Always over HTTPS. No HTTP fallback. |

**Credential sanitization in logs:**

```python
def sanitize_url(url):
    """Remove PAR tokens and credentials from URLs before logging."""
    import re
    # Remove PAR token from OCI URLs
    url = re.sub(r'/p/[A-Za-z0-9_-]+/', '/p/***REDACTED***/', url)
    # Remove any embedded credentials
    url = re.sub(r'://[^@]+@', '://***:***@', url)
    return url
```

### 9.2 HTTPS Certificate Validation

| Setting | Behavior |
|---|---|
| `verify_ssl: true` | Validates the NetScaler's TLS certificate against the system CA store. Recommended for production. |
| `verify_ssl: false` | Skips TLS certificate validation. Necessary for self-signed certificates (common on NetScaler appliances). A `urllib3` InsecureRequestWarning is suppressed to avoid log noise. |
| `verify_ssl: "/path/to/ca-bundle.crt"` | Validates against a custom CA bundle. Useful when NetScaler uses an internal CA. |

**Warning suppression for self-signed certs:**

```python
if not verify_ssl:
    import urllib3
    urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
```

### 9.3 Session Token Security

- Tokens are not written to disk.
- Tokens are passed only via Cookie headers over HTTPS.
- Tokens are explicitly invalidated via logout when no longer needed.
- Token timeout is set to 900 seconds to minimize the window of exposure.
- If the script is interrupted (e.g., SIGTERM), the token expires naturally after the timeout period.

### 9.4 OCI PAR URL Security

- **PAR URLs contain embedded authentication.** Anyone with the URL can upload files to the bucket. They must be treated as secrets.
- The PAR URL is stored in the config file, which must be permission-restricted (`0o600`).
- PAR URLs are redacted in all log output.
- PAR URLs should have an expiration date set in OCI (e.g., 1 year). Rotate before expiry.
- The PAR should be configured with **write-only** access (`ObjectWrite` or `AnyObjectWrite`) — not read access — to minimize the impact of a PAR URL leak.

### 9.5 File Permissions

| File/Directory | Permissions | Rationale |
|---|---|---|
| `config.yaml` | `0o600` (-rw-------) | Contains credentials and PAR URLs |
| Temp directory | `0o700` (drwx------) | Contains backup files with sensitive config |
| Temp backup files | `0o600` (-rw-------) | Contain NetScaler configuration, certs, keys |
| Log files | `0o640` (-rw-r-----) | May contain hostnames and deployment names (no creds) |
| Script file | `0o750` (-rwxr-x---) | Executable by owner and group |

### 9.6 Network Security

- The script communicates over HTTPS (TCP 443) only.
- No inbound connections are required on the orchestration host.
- Firewall rules should permit outbound HTTPS from the orchestration host to:
  - All NetScaler management IPs (port 443)
  - `objectstorage.<region>.oraclecloud.com` (port 443)

---

## 10. Multi-Deployment Logic

### 10.1 Processing Model: Sequential

All deployments are processed **sequentially** (one at a time), not in parallel. This design decision is intentional:

| Reason | Explanation |
|---|---|
| **Simplicity** | No threading/multiprocessing complexity, no race conditions, no shared state management. |
| **Resource conservation** | Only one backup file in transit at a time, minimizing disk and memory usage. |
| **Debuggability** | Log output is linear and chronological, easy to follow. |
| **NetScaler friendliness** | Backup creation is CPU/disk intensive. Parallel operations on the same or related NetScalers could cause performance issues. |
| **OCI rate limits** | Sequential uploads avoid potential rate limiting on OCI Object Storage. |

### 10.2 Iteration Logic

```python
def process_all_deployments(config, selected_deployments):
    """Process each selected deployment sequentially."""
    
    results = []
    total = len(selected_deployments)
    
    for index, (name, deploy_config) in enumerate(selected_deployments.items(), 1):
        logger.info(f"{'='*60}")
        logger.info(f"Processing deployment {index}/{total}: {name}")
        logger.info(f"{'='*60}")
        
        start_time = datetime.now()
        
        try:
            result = process_single_deployment(name, deploy_config, config['global'])
            duration = datetime.now() - start_time
            results.append({
                'name': name,
                'status': 'SUCCESS',
                'duration': duration,
                'details': f"Backup uploaded to OCI"
            })
        except DeploymentError as e:
            duration = datetime.now() - start_time
            logger.error(f"Deployment {name} failed: {e}")
            results.append({
                'name': name,
                'status': 'FAILED',
                'duration': duration,
                'details': str(e)
            })
        except Exception as e:
            duration = datetime.now() - start_time
            logger.exception(f"Unexpected error processing {name}")
            results.append({
                'name': name,
                'status': 'FAILED',
                'duration': duration,
                'details': f"Unexpected: {e}"
            })
    
    return results
```

### 10.3 Error Isolation Between Deployments

**Critical design principle:** A failure in deployment N must NOT prevent deployment N+1 from being attempted.

This is achieved by:

1. Each deployment is processed inside its own `try/except` block.
2. Each deployment uses its own `requests.Session` instance (no shared state).
3. Local file operations use deployment-specific filenames (no collisions).
4. Results are tracked in a list, not a single boolean.

**Exception hierarchy:**

```
Exception
├── ConfigurationError      → Config file invalid (fatal, exit immediately)
├── DeploymentError         → Per-deployment failure (non-fatal, continue)
│   ├── ConnectivityError   → NetScaler unreachable
│   ├── AuthenticationError → Login failed
│   ├── BackupError         → Backup creation failed
│   ├── DownloadError       → File download failed
│   └── UploadError         → OCI upload failed
└── Exception               → Unexpected error (non-fatal, logged with traceback)
```

### 10.4 Progress Tracking

During execution, the script maintains and logs:

- Current deployment index / total count (e.g., "Processing 2/3")
- Per-deployment step (e.g., "Authenticating...", "Creating backup...", "Downloading...", "Uploading...")
- Running totals of successes and failures
- Wall-clock duration per deployment

---

## 11. Command-Line Interface

### 11.1 Usage

```
usage: netscaler_backup.py [-h] (--all | --deployment NAME | --list)
                           [--config PATH] [--verbose] [--dry-run]

NetScaler Backup Automation Tool

Required (mutually exclusive):
  --all                 Back up all enabled deployments
  --deployment NAME     Back up a specific deployment by name
  --list                List all configured deployments and exit

Optional:
  -h, --help            Show this help message and exit
  --config PATH         Path to YAML configuration file
                        (default: ./config.yaml)
  --verbose, -v         Enable DEBUG-level logging
  --dry-run             Simulate operations without making changes
```

### 11.2 Flag Behaviors

| Flag | Behavior |
|---|---|
| `--all` | Iterates through all entries in `deployments:` where `enabled` is `true` (or not specified). Disabled deployments are listed as "SKIPPED" in the summary. |
| `--deployment NAME` | Processes exactly one deployment. If the deployment is disabled (`enabled: false`), it is still processed (explicit selection overrides the flag). If `NAME` does not exist in the config, the script prints an error and exits with code 2. |
| `--list` | Prints a table of all configured deployments showing: name, host, port, enabled status, and description. No API calls or backup operations are performed. Exits with code 0. |
| `--config PATH` | Overrides the default configuration file location. The file must exist and be readable. |
| `--verbose` | Sets the logging level to `DEBUG`, overriding the config file setting. Produces significantly more output including full HTTP request/response details (excluding credentials). |
| `--dry-run` | The script goes through all steps up to and including credential resolution and connectivity checks, but does NOT make any Nitro API calls or OCI uploads. Logs what WOULD be done at each step. Useful for validating config and connectivity without making changes. |

### 11.3 Exit Codes

| Exit Code | Meaning |
|---|---|
| **0** | All selected deployments completed successfully (or `--list` was used). |
| **1** | One or more deployments failed, but at least one succeeded. |
| **2** | Fatal error: configuration invalid, no deployments found, or the specified deployment does not exist. |
| **3** | All selected deployments failed. |

**Exit code logic:**

```python
def determine_exit_code(results):
    successes = sum(1 for r in results if r['status'] == 'SUCCESS')
    failures = sum(1 for r in results if r['status'] == 'FAILED')
    
    if failures == 0:
        return 0   # All succeeded
    elif successes > 0:
        return 1   # Partial success
    else:
        return 3   # All failed
```

---

## 12. Error Handling Strategy

### 12.1 Error Categories and Responses

| Error Category | Examples | Response | Continue? |
|---|---|---|---|
| **Configuration Errors** | Invalid YAML, missing required fields, unknown deployment name | Log error, exit(2) immediately | No — fatal |
| **Network Connectivity** | Host unreachable, connection refused, DNS failure | Log warning, skip deployment | Yes |
| **Authentication Failure** | Wrong credentials, account locked, 2FA required | Log error, skip deployment | Yes |
| **Backup Creation Failure** | Disk full on NetScaler, permission denied, resource conflict | Log error, attempt logout, skip deployment | Yes |
| **Download Failure (Method 1)** | File too large, systemfile endpoint unavailable | Try Method 2 | Maybe |
| **Download Failure (Method 2)** | rapi endpoint unavailable, network interruption | Log error, attempt logout, skip deployment | Yes |
| **Download Failure (Both methods)** | All download methods exhausted | Log error, attempt logout, skip deployment | Yes |
| **Upload Failure** | PAR expired, OCI unavailable, network timeout | Log error, preserve local file, attempt logout | Yes |
| **Logout Failure** | Network issue after operations | Log warning (non-fatal) | Yes |
| **Unexpected Exception** | Bug in script, unhandled edge case | Log full traceback, attempt cleanup, skip deployment | Yes |

### 12.2 Retry Logic

Transient failures (network timeouts, HTTP 503) trigger automatic retries with exponential backoff:

```python
def retry_with_backoff(func, max_attempts, initial_delay, *args, **kwargs):
    """
    Retry a function with exponential backoff.
    
    Args:
        func: Callable to retry
        max_attempts: Maximum number of attempts (including first)
        initial_delay: Seconds to wait before first retry
    
    Raises the last exception if all attempts fail.
    """
    last_exception = None
    
    for attempt in range(1, max_attempts + 1):
        try:
            return func(*args, **kwargs)
        except (requests.exceptions.Timeout,
                requests.exceptions.ConnectionError,
                requests.exceptions.HTTPError) as e:
            last_exception = e
            if attempt < max_attempts:
                delay = initial_delay * (2 ** (attempt - 1))  # Exponential backoff
                logger.warning(
                    f"Attempt {attempt}/{max_attempts} failed: {e}. "
                    f"Retrying in {delay}s..."
                )
                time.sleep(delay)
            else:
                logger.error(f"All {max_attempts} attempts failed.")
    
    raise last_exception
```

**Which operations are retried:**

| Operation | Retried? | Rationale |
|---|---|---|
| Login | Yes | Transient network issues |
| Backup creation | No | Not idempotent (could create duplicates) |
| File download | Yes | Transient network issues |
| OCI upload | Yes | Transient network/service issues |
| Logout | No | Best-effort only; if it fails, session expires naturally |

### 12.3 Error Logging Format

All errors are logged with context sufficient for debugging:

```
2026-05-08 14:02:33 [ERROR   ] deployment.production-ns1: Backup download failed
  Deployment: production-ns1
  Host: 10.1.1.100
  Operation: download_backup
  Method: systemfile_api
  HTTP Status: 200
  Error Code: 1090
  Error Message: File too large [Use other method to download the file]
  Filename: production-ns1_20260508_140000_backup.tgz
  Action: Falling back to /rapi/download method
```

---

## 13. Logging System

### 13.1 Logger Architecture

The script uses Python's `logging` module with a hierarchical logger structure:

```
root logger (WARNING)
└── netscaler_backup (configured level)
    ├── netscaler_backup.config    → Configuration loading/validation
    ├── netscaler_backup.auth      → Authentication and session management
    ├── netscaler_backup.backup    → Backup creation and download
    ├── netscaler_backup.upload    → OCI upload operations
    └── netscaler_backup.cleanup   → File cleanup and session logout
```

### 13.2 Log Handlers

| Handler | Target | Level | Purpose |
|---|---|---|---|
| **StreamHandler** | `sys.stdout` | Configurable | Human-readable console output for interactive use |
| **RotatingFileHandler** | Configurable path | Configurable | Persistent log file with rotation for audit and debugging |

### 13.3 Log Levels and What Gets Logged

| Level | When Used | Examples |
|---|---|---|
| **DEBUG** | Detailed technical information for diagnosing problems | Full HTTP request URLs (with redacted creds), response status codes, payload sizes, file sizes, timing details |
| **INFO** | Normal operation milestones | "Processing deployment 1/3: production-ns1", "Backup created successfully", "Upload complete", summary report |
| **WARNING** | Recoverable issues that may indicate problems | "SSL verification disabled", "Connectivity check failed, skipping deployment", "Logout failed, session will expire naturally" |
| **ERROR** | Failures that prevent a deployment from completing | "Authentication failed: invalid credentials", "Backup creation failed: disk full", "All download methods failed" |
| **CRITICAL** | Failures that prevent the entire script from running | "Configuration file not found", "Invalid YAML syntax", "No deployments configured" |

### 13.4 Log Rotation

```python
from logging.handlers import RotatingFileHandler

file_handler = RotatingFileHandler(
    filename=log_config['log_file'],
    maxBytes=log_config['max_file_size_mb'] * 1024 * 1024,
    backupCount=log_config['backup_count'],
    encoding='utf-8'
)
```

With default settings (`max_file_size_mb: 10`, `backup_count: 5`), the maximum disk usage for logs is 60 MB (10 MB active + 5 × 10 MB rotated).

### 13.5 Log Format

**Default format:**

```
%(asctime)s [%(levelname)-8s] %(name)s: %(message)s
```

**Example output:**

```
2026-05-08 14:00:01 [INFO    ] netscaler_backup: Starting NetScaler Backup Automation
2026-05-08 14:00:01 [INFO    ] netscaler_backup.config: Loaded configuration from /etc/ns_backup/config.yaml
2026-05-08 14:00:01 [INFO    ] netscaler_backup.config: Found 3 deployments (2 enabled, 1 disabled)
2026-05-08 14:00:01 [INFO    ] netscaler_backup: ============================================================
2026-05-08 14:00:01 [INFO    ] netscaler_backup: Processing deployment 1/2: production-ns1
2026-05-08 14:00:01 [INFO    ] netscaler_backup: ============================================================
2026-05-08 14:00:01 [DEBUG   ] netscaler_backup.auth: Credentials resolved via Tier 2 (per-deployment config)
2026-05-08 14:00:02 [INFO    ] netscaler_backup.auth: Connectivity check passed for 10.1.1.100:443
2026-05-08 14:00:02 [DEBUG   ] netscaler_backup.auth: POST https://10.1.1.100/nitro/v1/config/login
2026-05-08 14:00:03 [INFO    ] netscaler_backup.auth: Login successful, session timeout: 900s
2026-05-08 14:00:03 [INFO    ] netscaler_backup.backup: Creating full backup: production-ns1_20260508_140000_backup
2026-05-08 14:00:47 [INFO    ] netscaler_backup.backup: Backup created successfully (44 seconds)
2026-05-08 14:00:47 [DEBUG   ] netscaler_backup.backup: Attempting download via systemfile API...
2026-05-08 14:01:12 [INFO    ] netscaler_backup.backup: Backup downloaded: 47.3 MB in 25 seconds
2026-05-08 14:01:12 [INFO    ] netscaler_backup.upload: Uploading to OCI: prod/production-ns1/production-ns1_20260508_140000_backup.tgz
2026-05-08 14:01:38 [INFO    ] netscaler_backup.upload: Upload successful (26 seconds)
2026-05-08 14:01:38 [INFO    ] netscaler_backup.cleanup: Deleted local temp file
2026-05-08 14:01:39 [INFO    ] netscaler_backup.auth: Logout successful
```

### 13.6 Sensitive Data Handling in Logs

The following are **NEVER** logged, regardless of log level:

- Passwords (from any tier)
- Session tokens (NITRO_AUTH_TOKEN values)
- Full PAR URLs (the `/p/<token>/` segment is replaced with `/p/***REDACTED***/`)
- Base64-encoded file content

---

## 14. Dependencies and Requirements

### 14.1 Python Version

| Requirement | Version |
|---|---|
| **Minimum** | Python 3.8 |
| **Recommended** | Python 3.10+ |
| **Tested on** | Python 3.8, 3.9, 3.10, 3.11, 3.12 |

### 14.2 Python Package Dependencies

**`requirements.txt`:**

```
requests>=2.25.0,<3.0.0
PyYAML>=5.4.0,<7.0.0
urllib3>=1.26.0,<3.0.0
```

| Package | Min Version | Purpose | Notes |
|---|---|---|---|
| `requests` | 2.25.0 | HTTP client for all API interactions | The only non-stdlib runtime dependency for HTTP operations |
| `PyYAML` | 5.4.0 | YAML configuration file parser | 5.4+ required for `yaml.safe_load()` security fixes |
| `urllib3` | 1.26.0 | Underlying HTTP library (transitive via requests) | Listed explicitly for warning suppression compatibility |

All other imports are from the Python standard library.

### 14.3 NetScaler Requirements

| Requirement | Details |
|---|---|
| **Firmware** | Citrix ADC 12.0+ (Nitro API v1 must be available) |
| **API Access** | Nitro REST API must be enabled (it is by default on HTTPS) |
| **User Account** | A local or LDAP/RADIUS account with `superuser` or `sysadmin` privilege level, or a custom role with permissions for `systembackup` and `systemfile` resources |
| **HTTPS** | Management HTTPS must be enabled (typically port 443) |
| **Disk Space** | Sufficient free space on `/var/ns_sys_backup/` for the backup file (typically 50-200 MB) |
| **Max Sessions** | Ensure the account isn't limited to too few concurrent sessions (default is usually fine) |

**Recommended: Create a dedicated API user:**

```
add system user api_backup_user <password> -externalAuth DISABLED
bind system user api_backup_user superuser 0
set system user api_backup_user -allowedManagementInterface API
```

### 14.4 Network Requirements

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---|---|
| Orchestration Host | NetScaler NSIP | HTTPS | 443 | Nitro API calls and file download |
| Orchestration Host | `objectstorage.<region>.oraclecloud.com` | HTTPS | 443 | OCI Object Storage upload via PAR |
| Orchestration Host | DNS resolver | DNS | 53 | Resolve OCI hostnames (and NetScaler FQDNs if used) |

### 14.5 OCI Requirements

| Requirement | Details |
|---|---|
| **Object Storage bucket** | A bucket must exist in the desired OCI compartment and region |
| **Pre-Authenticated Request (PAR)** | A PAR must be created on the bucket with `AnyObjectWrite` or `AnyObjectReadWrite` access type |
| **PAR permissions** | The PAR creator must have `PAR_MANAGE`, `OBJECT_CREATE`, and `OBJECT_OVERWRITE` permissions |
| **PAR expiration** | Set appropriately (e.g., 1 year). The script does NOT create or manage PARs. |
| **PAR URL format** | Must be the full URL including the Object Storage hostname, PAR token, namespace, and bucket. Example: `https://objectstorage.us-ashburn-1.oraclecloud.com/p/<token>/n/<namespace>/b/<bucket>/o/` |

### 14.6 Orchestration Host Requirements

| Requirement | Details |
|---|---|
| **OS** | Any Linux distribution (tested on RHEL 8/9, Ubuntu 20.04/22.04, CentOS 7/8) |
| **Python** | 3.8+ with pip |
| **Disk space** | At least 2× the largest expected backup file size (for download + potential preservation on upload failure) |
| **Network** | Outbound HTTPS to NetScaler IPs and OCI endpoint |
| **User** | Non-root service account recommended |
| **Cron** | For scheduled execution (optional) |

---

## 15. Expected Inputs and Outputs

### 15.1 Inputs

#### 15.1.1 Configuration File (config.yaml)

- **Format:** YAML
- **Schema:** As defined in Section 4
- **Location:** Configurable via CLI, env var, or default paths
- **Permissions:** Must be readable by the script user; should be `0o600`

#### 15.1.2 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `NETSCALER_BACKUP_CONFIG` | No | Override configuration file path |
| `NETSCALER_<DEPLOYMENT>_USERNAME` | No | Tier 1 credential: username for specific deployment |
| `NETSCALER_<DEPLOYMENT>_PASSWORD` | No | Tier 1 credential: password for specific deployment |

#### 15.1.3 Command-Line Arguments

As defined in Section 11.

### 15.2 Outputs

#### 15.2.1 Log Output (Console)

Human-readable log messages to stdout during execution. Verbosity controlled by log level configuration and `--verbose` flag.

#### 15.2.2 Log File

Persistent log file at the configured path with rotation. Contains the same information as console output (potentially at a more verbose level).

#### 15.2.3 Exit Code

Integer exit code indicating overall success/failure (see Section 11.3).

#### 15.2.4 Backup Files in OCI Object Storage

For each successful deployment, a `.tgz` file is stored in OCI at:

```
<bucket>/<upload_prefix>/<deployment_name>/<backup_filename>.tgz
```

**Example object paths:**

```
ns-backups/prod/production-ns1/production-ns1_20260508_140000_backup.tgz
ns-backups/netscaler-backups/staging-ns1/staging-ns1_20260508_140215_backup.tgz
```

#### 15.2.5 Summary Report (Console)

A formatted table printed at the end of execution showing the status of each deployment.

#### 15.2.6 Local Temporary Files (Only on Failure)

If an OCI upload fails, the downloaded backup file is preserved in the temp directory. The file path is logged at WARNING level.

---

## 16. Example Scenarios

### 16.1 Scenario 1: Backing Up All 3 Configured NetScalers (All Succeed)

**Configuration:** 3 deployments defined, all enabled. Using `--all`.

**Command:**

```bash
$ python3 netscaler_backup.py --all --config /etc/ns_backup/config.yaml
```

**Execution timeline:**

```
14:00:00  Script starts, parses args (--all)
14:00:00  Loads /etc/ns_backup/config.yaml
14:00:00  Validates config: 3 deployments found, 3 enabled
14:00:00  Creates temp directory /tmp/ns_backups/
14:00:00  ============================================================
14:00:00  Processing deployment 1/3: production-ns1 (10.1.1.100)
14:00:00  ============================================================
14:00:00  Credentials resolved: Tier 1 (env var NETSCALER_PRODUCTION_NS1_*)
14:00:01  TCP connectivity check: 10.1.1.100:443 ✓
14:00:02  Nitro login successful (session timeout: 900s)
14:00:02  Creating full backup: production-ns1_20260508_140002
14:00:45  Backup created (43s). File: /var/ns_sys_backup/production-ns1_20260508_140002.tgz
14:00:45  Downloading via systemfile API...
14:01:10  Downloaded: 47.3 MB (25s)
14:01:10  Uploading to OCI: prod/production-ns1/production-ns1_20260508_140002.tgz
14:01:36  Upload complete (26s)
14:01:36  Deleted local temp file
14:01:37  Nitro logout successful
14:01:37  ============================================================
14:01:37  Processing deployment 2/3: staging-ns1 (10.2.1.100)
14:01:37  ============================================================
14:01:37  Credentials resolved: Tier 3 (global defaults)
14:01:38  TCP connectivity check: 10.2.1.100:443 ✓
14:01:39  Nitro login successful
14:01:39  Creating full backup: staging-ns1_20260508_140139
14:02:05  Backup created (26s)
14:02:05  Downloading via systemfile API...
14:02:18  Downloaded: 22.1 MB (13s)
14:02:18  Uploading to OCI: netscaler-backups/staging-ns1/staging-ns1_20260508_140139.tgz
14:02:31  Upload complete (13s)
14:02:31  Deleted local temp file
14:02:32  Nitro logout successful
14:02:32  ============================================================
14:02:32  Processing deployment 3/3: lab-ns1 (192.168.1.50)
14:02:32  ============================================================
14:02:32  Credentials resolved: Tier 2 (per-deployment config)
14:02:33  TCP connectivity check: 192.168.1.50:443 ✓
14:02:34  Nitro login successful
14:02:34  Creating full backup: lab-ns1_20260508_140234
14:02:48  Backup created (14s)
14:02:48  Downloading via systemfile API...
14:02:54  Downloaded: 8.7 MB (6s)
14:02:54  Uploading to OCI: netscaler-backups/lab-ns1/lab-ns1_20260508_140234.tgz
14:03:01  Upload complete (7s)
14:03:01  Deleted local temp file
14:03:02  Nitro logout successful

============================================================
  NETSCALER BACKUP SUMMARY
============================================================
  Deployment             | Status    | Duration | Details
  -----------------------+-----------+----------+-----------
  production-ns1         | SUCCESS   | 1m 37s   | Uploaded to OCI
  staging-ns1            | SUCCESS   | 0m 55s   | Uploaded to OCI
  lab-ns1                | SUCCESS   | 0m 30s   | Uploaded to OCI
============================================================
  Total: 3 succeeded, 0 failed, 0 skipped
============================================================

$ echo $?
0
```

### 16.2 Scenario 2: Backing Up One Specific Deployment

**Command:**

```bash
$ python3 netscaler_backup.py --deployment staging-ns1
```

**Behavior:**

- Only the `staging-ns1` deployment is processed.
- Even if other deployments exist in the config, they are ignored.
- The summary report shows only one entry.
- If `staging-ns1` has `enabled: false` in the config, it is **still** processed (explicit selection overrides).

### 16.3 Scenario 3: Handling a Failure in Deployment 2 of 3

**Setup:** `staging-ns1` has incorrect credentials configured.

**Command:**

```bash
$ python3 netscaler_backup.py --all
```

**Execution timeline (abbreviated):**

```
14:00:00  Processing deployment 1/3: production-ns1
14:01:37  production-ns1: SUCCESS
14:01:37  Processing deployment 2/3: staging-ns1
14:01:38  TCP connectivity check: 10.2.1.100:443 ✓
14:01:39  Nitro login attempt...
14:01:39  [ERROR] Authentication failed for staging-ns1: HTTP 401 - Invalid credentials
14:01:39  [ERROR] Deployment staging-ns1 failed: AuthenticationError: Invalid credentials
14:01:39  Processing deployment 3/3: lab-ns1
14:03:02  lab-ns1: SUCCESS

============================================================
  NETSCALER BACKUP SUMMARY
============================================================
  Deployment             | Status    | Duration | Details
  -----------------------+-----------+----------+-----------
  production-ns1         | SUCCESS   | 1m 37s   | Uploaded to OCI
  staging-ns1            | FAILED    | 0m 02s   | AuthenticationError: Invalid credentials
  lab-ns1                | SUCCESS   | 1m 23s   | Uploaded to OCI
============================================================
  Total: 2 succeeded, 1 failed, 0 skipped
============================================================

$ echo $?
1
```

**Key behaviors demonstrated:**

- `staging-ns1` fails at the authentication step.
- The error is logged with details.
- `lab-ns1` is still processed (error isolation).
- The exit code is `1` (partial success).
- The summary clearly shows which deployment failed and why.

### 16.4 Scenario 4: Download Fallback to Method 2

**Setup:** `production-ns1` has a large config (backup > 32 MB), running firmware 13.1.56+.

```
14:00:45  Downloading via systemfile API...
14:00:46  [WARNING] systemfile download failed: File too large [Use other method to download the file]
14:00:46  Falling back to /rapi/download method...
14:00:46  Downloading via /rapi/download (streaming)...
14:01:25  Downloaded: 78.4 MB (39s, streaming)
14:01:25  Uploading to OCI...
```

---

## 17. Production Deployment Guide

### 17.1 Installation Steps

```bash
# 1. Create a service account (recommended)
sudo useradd -r -s /bin/false -m -d /opt/ns_backup ns_backup

# 2. Create directory structure
sudo mkdir -p /opt/ns_backup/{bin,config,logs}
sudo chown -R ns_backup:ns_backup /opt/ns_backup

# 3. Install Python dependencies
sudo -u ns_backup pip3 install --user requests PyYAML

# 4. Deploy the script
sudo cp netscaler_backup.py /opt/ns_backup/bin/
sudo chmod 750 /opt/ns_backup/bin/netscaler_backup.py
sudo chown ns_backup:ns_backup /opt/ns_backup/bin/netscaler_backup.py

# 5. Deploy the configuration
sudo cp config.yaml /opt/ns_backup/config/
sudo chmod 600 /opt/ns_backup/config/config.yaml
sudo chown ns_backup:ns_backup /opt/ns_backup/config/config.yaml

# 6. Create temp and log directories
sudo mkdir -p /tmp/ns_backups
sudo chown ns_backup:ns_backup /tmp/ns_backups
sudo chmod 700 /tmp/ns_backups

sudo touch /var/log/netscaler_backup.log
sudo chown ns_backup:ns_backup /var/log/netscaler_backup.log
```

### 17.2 Configuration Setup

1. Copy the example `config.yaml` to `/opt/ns_backup/config/config.yaml`.
2. Edit the file to add your NetScaler deployments, credentials, and OCI PAR URL.
3. Verify the configuration:

```bash
sudo -u ns_backup python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml \
    --list
```

### 17.3 Testing Procedures

**Step 1: Validate configuration:**

```bash
sudo -u ns_backup python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml \
    --list
```

**Step 2: Dry run (no API calls):**

```bash
sudo -u ns_backup python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml \
    --all --dry-run --verbose
```

**Step 3: Single deployment test:**

```bash
sudo -u ns_backup python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml \
    --deployment lab-ns1 --verbose
```

**Step 4: Full run:**

```bash
sudo -u ns_backup python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml \
    --all --verbose
```

**Step 5: Verify the backup exists in OCI:**

Use the OCI Console or CLI to confirm the backup files are present in the expected bucket and prefix.

### 17.4 Cron Job Setup

**Daily backup at 2:00 AM:**

```bash
# Edit crontab for the service account
sudo crontab -u ns_backup -e
```

**Add the following entry:**

```cron
# NetScaler Configuration Backup - Daily at 2:00 AM
0 2 * * * /usr/bin/python3 /opt/ns_backup/bin/netscaler_backup.py --config /opt/ns_backup/config/config.yaml --all >> /var/log/netscaler_backup_cron.log 2>&1
```

**Explanation:**

| Field | Value | Meaning |
|---|---|---|
| Minute | `0` | At minute 0 |
| Hour | `2` | At 2 AM |
| Day of month | `*` | Every day |
| Month | `*` | Every month |
| Day of week | `*` | Every day of week |

**Cron output redirection:** `>> ... 2>&1` appends stdout and stderr to a separate cron log file. This captures any output that occurs before the script's own logging is initialized (e.g., Python import errors).

### 17.5 Monitoring and Alerting

**Option 1: Exit code monitoring (simplest)**

Wrap the cron command in a monitoring script:

```bash
#!/bin/bash
# /opt/ns_backup/bin/run_backup.sh

/usr/bin/python3 /opt/ns_backup/bin/netscaler_backup.py \
    --config /opt/ns_backup/config/config.yaml --all

EXIT_CODE=$?

if [ $EXIT_CODE -ne 0 ]; then
    echo "NetScaler backup failed with exit code $EXIT_CODE" | \
        mail -s "ALERT: NetScaler Backup Failure" ops-team@company.com
fi

exit $EXIT_CODE
```

**Option 2: Log file monitoring**

Use a log monitoring tool (e.g., `logwatch`, `fail2ban`, or a SIEM) to watch for `[ERROR]` or `FAILED` in the log file:

```bash
# Simple grep-based check
ERRORS=$(grep -c "\\[ERROR" /var/log/netscaler_backup.log)
if [ "$ERRORS" -gt 0 ]; then
    echo "Found $ERRORS errors in today's backup log"
fi
```

**Option 3: OCI monitoring**

Set up OCI Monitoring/Events to alert if no new objects appear in the backup bucket within the expected timeframe (e.g., 24 hours + buffer).

### 17.6 Maintenance Tasks

| Task | Frequency | Procedure |
|---|---|---|
| **Rotate OCI PAR URL** | Before expiration (e.g., annually) | Create new PAR in OCI Console, update config.yaml, test with `--deployment` + `--verbose` |
| **Update Python packages** | Quarterly | `pip3 install --upgrade requests PyYAML` |
| **Review log files** | Weekly | Check for recurring warnings or errors |
| **Verify backup integrity** | Monthly | Download a random backup from OCI, extract, and verify contents |
| **Update credentials** | Per security policy | Update in config.yaml or environment variables, test with `--deployment` |
| **Review disk usage** | Monthly | Check `/tmp/ns_backups/` for orphaned files from failed uploads |
| **NetScaler disk cleanup** | Monthly | Check `/var/ns_sys_backup/` on each NetScaler for accumulated backups |

---

## Appendix A: Complete Exception Hierarchy

```python
class NetScalerBackupError(Exception):
    """Base exception for all script errors."""
    pass

class ConfigurationError(NetScalerBackupError):
    """Fatal: configuration file is invalid or missing."""
    pass

class DeploymentError(NetScalerBackupError):
    """Non-fatal: a single deployment failed."""
    pass

class ConnectivityError(DeploymentError):
    """NetScaler is unreachable on the network."""
    pass

class AuthenticationError(DeploymentError):
    """Login to NetScaler failed (wrong credentials, account locked, etc.)."""
    pass

class BackupError(DeploymentError):
    """Backup creation on NetScaler failed."""
    pass

class DownloadError(DeploymentError):
    """Backup file download from NetScaler failed."""
    pass

class UploadError(DeploymentError):
    """Backup file upload to OCI failed."""
    pass

class CredentialError(DeploymentError):
    """No credentials could be resolved for a deployment."""
    pass
```

## Appendix B: OCI PAR URL Creation Quick Reference

To create a PAR for the backup bucket:

**Via OCI Console:**

1. Navigate to **Object Storage > Buckets > [your-bucket]**
2. Click **Pre-Authenticated Requests** in the left menu
3. Click **Create Pre-Authenticated Request**
4. Configure:
   - **Name:** `netscaler-backup-write`
   - **Pre-Authenticated Request Target:** Objects (prefix or all)
   - **Access Type:** Permit object writes
   - **Expiration:** Set to desired date (e.g., 1 year from now)
5. Click **Create**
6. **IMMEDIATELY copy the URL** — it is shown only once

**Via OCI CLI:**

```bash
oci os preauth-request create \
    --bucket-name ns-backups \
    --name netscaler-backup-write \
    --access-type AnyObjectWrite \
    --time-expires "2027-05-08T00:00:00Z"
```

The output `access-uri` must be prepended with:
`https://objectstorage.<region>.oraclecloud.com`

## Appendix C: NetScaler API User Creation

```
# Create a dedicated backup user on NetScaler CLI
add system user api_backup_user <strong_password> -externalAuth DISABLED -timeout 900

# Bind to superuser command policy (required for systembackup operations)
bind system user api_backup_user superuser 0

# Restrict to API-only access (no GUI/CLI login)
set system user api_backup_user -allowedManagementInterface API

# Verify
show system user api_backup_user
```

## Appendix D: File Naming Convention

**Template:** `{deployment_name}_{timestamp}_backup`

**Expansion example:**

| Placeholder | Value |
|---|---|
| `{deployment_name}` | `production-ns1` |
| `{timestamp}` | `20260508_140000` |

**Result:** `production-ns1_20260508_140000_backup`

**On NetScaler:** `/var/ns_sys_backup/production-ns1_20260508_140000_backup.tgz`

**In OCI:** `<bucket>/prod/production-ns1/production-ns1_20260508_140000_backup.tgz`

---

*End of specification. This document provides all information necessary to implement the complete NetScaler Backup Automation solution.*
