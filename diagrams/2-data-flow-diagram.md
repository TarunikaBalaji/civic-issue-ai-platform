# End-to-End Data Flow Diagram

```mermaid
flowchart TD
    %% Citizen Input Sources
    subgraph "Input Sources"
        C[👤 Citizen Report<br/>Image + Voice + Text]
        IOT[🌡️ IoT Sensors<br/>Environmental Data]
    end

    %% Initial Processing
    subgraph "Data Capture"
        GPS[📍 GPS Auto-tagging<br/>Location + Timestamp]
        COMP[📱 Image Compression<br/>Metadata Extraction]
        OFFLINE[💾 Offline Storage<br/>Local SQLite Queue]
    end

    %% Network Sync
    SYNC[🔄 Network Sync<br/>Background Upload]

    %% AI Processing Pipeline
    subgraph "AI Processing Engine"
        AUTH[🔍 Image Authentication<br/>EXIF Validation<br/>Tampering Detection]
        CLASS[🏷️ Content Classification<br/>Issue Type Detection<br/>Severity Assessment]
        NLP[🗣️ NLP Processing<br/>Voice-to-Text<br/>Intent Analysis]
        DEDUP[🔗 Deduplication<br/>Geo-spatial Clustering<br/>Similarity Detection]
    end

    %% Prioritization & Routing
    subgraph "Intelligent Routing"
        PRIORITY[⚡ Priority Scoring<br/>Multi-factor Algorithm<br/>SLA Assignment]
        ROUTE[🎯 Department Routing<br/>Auto-assignment<br/>Workflow Trigger]
    end

    %% Department Processing
    subgraph "Department Workflow"
        QUEUE[📋 Department Queue<br/>Priority Sorting<br/>SLA Timers]
        ASSIGN[👷 Task Assignment<br/>Field Team Allocation]
        PROGRESS[🔄 Status Updates<br/>Progress Tracking<br/>Evidence Upload]
    end

    %% Resolution & Validation
    subgraph "Resolution Process"
        RESOLVE[✅ Issue Resolution<br/>Evidence Documentation<br/>Quality Check]
        VALIDATE[👍 Citizen Validation<br/>Satisfaction Rating<br/>Feedback Collection]
    end

    %% Notification & Analytics
    subgraph "Communication & Analytics"
        NOTIFY[📢 Real-time Notifications<br/>SMS + Push + Email]
        ANALYTICS[📊 Performance Analytics<br/>SLA Tracking<br/>Predictive Insights]
        FEEDBACK[🔄 Continuous Improvement<br/>ML Model Updates]
    end

    %% Data Storage
    subgraph "Data Persistence"
        STRUCT[(🗃️ PostgreSQL<br/>Structured Data)]
        DOCS[(📄 MongoDB<br/>Documents & Images)]
        CACHE[(⚡ Redis<br/>Real-time Cache)]
    end

    %% Flow Connections
    C --> GPS
    C --> COMP
    GPS --> OFFLINE
    COMP --> OFFLINE
    OFFLINE --> SYNC
    
    IOT --> SYNC
    
    SYNC --> AUTH
    AUTH --> CLASS
    AUTH --> NLP
    CLASS --> DEDUP
    NLP --> DEDUP
    
    DEDUP --> PRIORITY
    PRIORITY --> ROUTE
    
    ROUTE --> QUEUE
    QUEUE --> ASSIGN
    ASSIGN --> PROGRESS
    
    PROGRESS --> RESOLVE
    RESOLVE --> VALIDATE
    
    VALIDATE --> NOTIFY
    VALIDATE --> ANALYTICS
    ANALYTICS --> FEEDBACK
    
    %% Data Storage Connections
    SYNC --> STRUCT
    SYNC --> DOCS
    AUTH --> DOCS
    CLASS --> STRUCT
    PRIORITY --> STRUCT
    PROGRESS --> STRUCT
    RESOLVE --> STRUCT
    VALIDATE --> STRUCT
    ANALYTICS --> CACHE
    
    %% Notification Triggers
    ROUTE --> NOTIFY
    PROGRESS --> NOTIFY
    RESOLVE --> NOTIFY

    %% Styling
    classDef input fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef capture fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    classDef ai fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef routing fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef workflow fill:#e8f5e8,stroke:#388e3c,stroke-width:2px
    classDef resolution fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef communication fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    classDef storage fill:#fff8e1,stroke:#f9a825,stroke-width:2px

    class C,IOT input
    class GPS,COMP,OFFLINE,SYNC capture
    class AUTH,CLASS,NLP,DEDUP ai
    class PRIORITY,ROUTE routing
    class QUEUE,ASSIGN,PROGRESS workflow
    class RESOLVE,VALIDATE resolution
    class NOTIFY,ANALYTICS,FEEDBACK communication
    class STRUCT,DOCS,CACHE storage
```

## Data Flow Overview

This diagram illustrates the complete end-to-end data flow from issue reporting to resolution:

### Key Flow Stages:

1. **Input Sources**: Citizens report issues via mobile app, IoT sensors detect environmental problems
2. **Data Capture**: GPS tagging, image processing, offline storage for reliability
3. **AI Processing**: Authentication, classification, NLP analysis, and deduplication
4. **Intelligent Routing**: Priority scoring and automatic department assignment
5. **Department Workflow**: Queue management, task assignment, and progress tracking
6. **Resolution Process**: Issue resolution with evidence and citizen validation
7. **Communication & Analytics**: Real-time notifications and performance insights

### Data Persistence:
- **PostgreSQL**: Structured data (users, complaints, workflows)
- **MongoDB**: Documents and images with metadata
- **Redis**: Real-time caching and session management

The flow ensures data integrity, real-time processing, and comprehensive tracking throughout the issue lifecycle.