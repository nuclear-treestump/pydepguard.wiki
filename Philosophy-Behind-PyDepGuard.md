# PyDepGuard Philosophy

PyDepGuard was written on the explicit assumption that code is not to be trusted. End of sentence. It is designed to assume hostile in every case until proven otherwise. This is proven through the \_\_init__ process.

This is the PyDepGuard Secure Boot Process

To my knowledge, this is the first of its kind.

The red colored block is when user code is finally executed.

```mermaid
flowchart TD
    subgraph init
    A[Code Flow] -->|Check Secure Boot| B{Are we running standalone tools?}
    B -->|Yes| C(Skip Secure Boot, only forward standalone tools to interpreter)
    B -->|No| C2(Begin Secure  Boot) -->|Secure Boot Stage 0| C3(Read Manifest if provided from env vars)
    C3 --> C4(Grab hmac key from env vars. Confirm signature of manifest.) --> C5(Store Secrets if requested by manifest) --> C6(Delete ENV vars holding manifest and hmac key)
    C6 --> D
    C2 -->|Secure Boot Stage 0| D(Grab IDs and SHA256 of all functions, take snapshot. Seal with MappingProxyType)
    D --> |Secure Boot Stage 1| E("Activate Watchdogs that randomly between 5-20 seconds check if id() map has changed")
    E --> |Secure Boot Stage 2| F("Validate RSA signatures for ALL PyDepGuard functions from public key numbers embedded in __init__.py")
    F --> |Secure Boot Stage 3| G("Timebox all PyDepGuard functions to secure against timetravel attacks")
    G --> |Booted| H("Load __main__.py")
    end 
    H --> |If Manifest| I("Preload Airjail restrictions and bypass CLI") --> N
    subgraph main
    H ---> J("Process CLI arguments")
    J --> K("Examine usercode and identify dependencies")
    K --> |If 'jit_deps' enabled| L("Enable JIT Dependency Resolution")
    K --> |If 'jit_deps disabled| L2("Disable JIT Dependency Resolution") --> M
    L --> M("Airjail initialization")
    end
    subgraph venv
    M --> N("Spin up venv with airjail restrictions") -->|If Manifest|S2("Apply Manifest Restrictions and allowances")-->S3
    N --> O("Create capability allow-list")
    O --> P("Install PyDepGuard at root of venv")
    P --> Q("Initialize user script into directory")
    S3 --> C2
    R --> S3("Execute PyDepGuard run CLI with Manifest key in env")
    S3 --> T2("Read Manifest and prep allowances") --> T3("Patch builtins") --> S
    S("Execute usercode in runpy, in the venv. Block builtins for non-whitelisted capabilities")
    Q --> R("Preload PYDEP_MANIFEST and related env keys")
    S --> T("Process log from run")
    end
    T --> U("Exit")
     S:::Rose
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236

```