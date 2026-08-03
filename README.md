```mermaid
graph TD
    %% Define High-Contrast Styles (Forcing black text color)
    classDef startEnd fill:#FFD6FF,stroke:#333,stroke-width:2px,color:#000000;
    classDef process fill:#E7ECEF,stroke:#333,stroke-width:1px,color:#000000;
    classDef decision fill:#FDFFB6,stroke:#333,stroke-width:1px,color:#000000;
    classDef error fill:#FFADAD,stroke:#333,stroke-width:1px,color:#000000;
    classDef success fill:#CAFFBF,stroke:#333,stroke-width:1px,color:#000000;

    Start([Start: Triggered by Scheduler]) --> GetWAN[Get Current WAN Interface IP]
    GetWAN --> ResolveDNS[Resolve cfRecordName via dnsServer]
    ResolveDNS --> CheckIP{currentIp !=<br>cloudflareIp?}

    %% IP Check Branch
    CheckIP -- No --> ExitSilent([End: Exit Silently])
    CheckIP -- Yes --> LogMismatch[Log: IP mismatch detected]

    LogMismatch --> CheckID{Is cfRecordId<br>empty ""?}

    %% ID Check Branch
    CheckID -- Yes --> FetchID[Fetch Record ID via GET API]
    FetchID --> CheckFetch{Was API fetch<br>successful?}
    
    CheckFetch -- No --> Abort[Set proceedWithUpdate = false]
    CheckFetch -- Yes --> ParseID[Parse & Extract Record ID]
    ParseID --> LogID[Log: Auto-Discovery Success<br>Print ID for User]
    LogID --> CheckProceed

    CheckID -- No --> CheckProceed{proceedWithUpdate<br>== true?}

    %% Proceed Branch
    Abort --> CheckProceed
    CheckProceed -- No --> ExitAbort([End: Abort Update])
    CheckProceed -- Yes --> PushIP[Push IP update via PUT API]

    %% Final Update Branch
    PushIP --> CheckUpdate{Was API update<br>successful?}
    CheckUpdate -- No --> LogFail[Log: Failed to update IP]
    CheckUpdate -- Yes --> LogSuccess[Log: Successfully updated IP]

    LogFail --> End([End])
    LogSuccess --> End

    %% Apply Styles
    class Start,ExitSilent,ExitAbort,End startEnd;
    class GetWAN,ResolveDNS,LogMismatch,FetchID,ParseID,LogID,PushIP process;
    class CheckIP,CheckID,CheckFetch,CheckProceed,CheckUpdate decision;
    class LogFail,Abort error;
    class LogSuccess success;
```
