# PyDepGuard Philosophy

PyDepGuard was written on the explicit assumption that code is not to be trusted. End of sentence. It is designed to assume hostile in every case until proven otherwise. This is proven through the \_\_init__ process.

This is the PyDepGuard Secure Boot Process

To my knowledge, this is the first of its kind.

The red colored block is when user code is finally executed.

```mermaid
---
config:
  layout: dagre
---
flowchart TD
 subgraph init["init"]
        B{"Are we running standalone tools?"}
        A["Code Flow"]
        C("Skip Secure Boot, only forward standalone tools to interpreter")
        C3("Read Manifest if provided from env vars")
        C2("Begin Secure  Boot")
        C6("Delete ENV vars holding manifest and hmac key")
        C5("Store Secrets if requested by manifest")
        C4("Grab hmac key from env vars. Confirm signature of manifest.")
        D("Grab IDs and SHA256 of all functions, take snapshot. Seal with MappingProxyType")
        E("Activate Watchdogs that randomly between 5-20 seconds check if id() map has changed")
        F("Validate RSA signatures for ALL PyDepGuard functions from public key numbers embedded in __init__.py")
        G("Timebox all PyDepGuard functions to secure against timetravel attacks")
        H("Load __main__.py")
  end
 subgraph main["main"]
        J("Process CLI arguments")
        K("Examine usercode and identify dependencies")
        L("Enable JIT Dependency Resolution")
        M("Airjail initialization")
        L2("Disable JIT Dependency Resolution")
  end
 subgraph venv["venv"]
        S3("Execute PyDepGuard run CLI with Manifest key in env")
        S2("Apply Manifest Restrictions and allowances")
        N("Spin up venv with airjail restrictions")
        O("Create capability allow-list")
        P("Install PyDepGuard at root of venv")
        Q("Initialize user script into directory")
        R("Preload PYDEP_MANIFEST and related env keys")
        S("Execute usercode in runpy, in the venv. Block builtins for non-whitelisted capabilities")
        T3("Patch builtins")
        T2("Read Manifest and prep allowances")
        T("Process log from run")
  end
 subgraph keys["keys"]
    direction LR
        Key1["Parent \_\_init__ State"]
        Key2["Parent \_\_main__ State"]
        Key3["Airjail Configuration"]
        Key4["Child Execution + Shortcuts"]
        Key5["User Code Execute"]
  end
    A -- Check Secure Boot --> B
    B -- Yes --> C
    B -- No --> C2
    C2 -- Secure Boot Stage 0 --> C3 & D
    C3 --> C4
    C4 --> C5
    C5 --> C6
    C6 --> D
    D -- Secure Boot Stage 1 --> E
    E -- Secure Boot Stage 2 --> F
    F -- Secure Boot Stage 3 --> G
    G -- Booted --> H
    H -- If Manifest --> I("Preload Airjail restrictions and bypass CLI")
    I --> N
    H ---> J
    J --> K
    K -- If 'jit_deps' enabled --> L
    K -- If 'jit_deps disabled --> L2
    L2 --> M
    L --> M
    M --> N
    N -- If Manifest --> S2
    S2 --> S3
    N --> O
    O --> P
    P --> Q
    S3 --> C2 & T2
    R --> S3
    T2 --> T3
    T3 --> S
    Q --> R
    S --> T
    T --> U("Exit")
     B:::Sky
     C:::Sky
     C3:::Sky
     C2:::Sky
     C6:::Sky
     C5:::Sky
     C4:::Sky
     D:::Sky
     E:::Sky
     F:::Sky
     G:::Sky
     H:::Sky
     J:::Peach
     K:::Peach
     L:::Peach
     M:::Peach
     L2:::Peach
     S3:::Pine
     S2:::Pine
     N:::Aqua
     O:::Aqua
     P:::Aqua
     Q:::Aqua
     R:::Aqua
     S:::Rose
     T3:::Pine
     T2:::Pine
     T:::Pine
     Key1:::Sky
     Key2:::Peach
     Key3:::Aqua
     Key4:::Pine
     Key5:::Rose
     I:::Peach
     I:::Pine
     U:::Sky
    classDef Sky stroke-width:1px, stroke-dasharray:none, stroke:#374D7C, fill:#E2EBFF, color:#374D7C
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Aqua stroke-width:1px, stroke-dasharray:none, stroke:#46EDC8, fill:#DEFFF8, color:#378E7A
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF


```