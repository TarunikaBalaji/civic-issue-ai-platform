# System Architecture Diagram

```mermaid
graph TB
    %% Presentation Layer
    subgraph "Presentation Layer"
        CA[Citizen App<br/>Mobile/Web]
        AP[Admin Portal<br/>Web Dashboard]
        DD[Department Dashboard<br/>Web Interface]
    end

    %% API Gateway Layer
    subgraph "API Gateway Layer"
        AG[API Gateway<br/>Authentication | Rate Limiting<br/>Load Balancing | Routing]
    end

    %% Business Logic Layer
    subgraph "Business Logic Layer"
        subgraph "Core Services"
            IS[Issue Service]
            US[User Service]
            AS[Auth Service]
        end
        
        subgraph "AI Services"
            AIE[AI Engine<br/>Image Verification<br/>NLP Processing<br/>Classification]
            ANA[Analytics Engine<br/>Predictive Models<br/>Reporting]
        end
        
        subgraph "Support Services"
            NS[Notification Service]
            WE[Workflow Engine]
            INS[Integration Service]
        end
    end

    %% Data Layer
    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Structured Data<br/>Users, Complaints)]
        MG[(MongoDB<br/>Documents<br/>Images, Metadata)]
        RD[(Redis Cache<br/>Sessions<br/>Real-time Data)]
    end

    %% External Integrations
    subgraph "External Integrations"
        AA[Aadhaar API]
        SMS[SMS Gateway]
        GA[Government APIs]
        MS[Maps Service]
        IVR[IVR System]
        CS[Cloud Storage]
    end

    %% IoT Layer
    subgraph "IoT Integration Layer"
        subgraph "Sensor Network"
            WS[Water Level Sensors]
            AQ[Air Quality Sensors]
            TF[Traffic Flow Sensors]
            NL[Noise Level Monitors]
        end
        
        subgraph "IoT Pipeline"
            MB[MQTT Broker]
            DP[Data Pipeline]
            TA[Threshold Analytics]
        end
    end

    %% Connections
    CA --> AG
    AP --> AG
    DD --> AG
    
    AG --> IS
    AG --> US
    AG --> AS
    AG --> AIE
    AG --> NS
    AG --> WE
    
    IS --> PG
    IS --> MG
    IS --> RD
    
    US --> PG
    AS --> PG
    AIE --> MG
    ANA --> PG
    ANA --> MG
    
    NS --> SMS
    INS --> AA
    INS --> GA
    INS --> MS
    INS --> IVR
    
    WS --> MB
    AQ --> MB
    TF --> MB
    NL --> MB
    
    MB --> DP
    DP --> TA
    TA --> IS
    
    MG --> CS

    %% Styling
    classDef presentation fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef gateway fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef business fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef data fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef external fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef iot fill:#f1f8e9,stroke:#33691e,stroke-width:2px

    class CA,AP,DD presentation
    class AG gateway
    class IS,US,AS,AIE,ANA,NS,WE,INS business
    class PG,MG,RD data
    class AA,SMS,GA,MS,IVR,CS external
    class WS,AQ,TF,NL,MB,DP,TA iot
```

## Architecture Overview

This diagram shows the complete system architecture with five main layers:

1. **Presentation Layer**: User interfaces for citizens, administrators, and department officials
2. **API Gateway Layer**: Centralized entry point with security, routing, and load balancing
3. **Business Logic Layer**: Core services, AI processing, and workflow management
4. **Data Layer**: Multi-database architecture for different data types
5. **External Integrations**: Government APIs, communication services, and third-party systems
6. **IoT Integration Layer**: Sensor networks and real-time data processing

The architecture follows microservices principles with clear separation of concerns and scalable components.