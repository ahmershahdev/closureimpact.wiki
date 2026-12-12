# Architecture and data

The preview has a loopback Nginx gateway, a static portfolio and MkDocs report, and a Streamlit
explorer. ClamAV scans uploaded content through the private Docker network.

```mermaid
flowchart LR
  Browser --> Gateway["Nginx on loopback"]
  Gateway --> Site["Portfolio and MkDocs report"]
  Gateway <-->|"HTTP and WebSocket"| Explorer["Streamlit explorer"]
  Explorer -->|"Bounded CSV or gzip upload"| Validator["Content validation"]
  Validator --> Scanner["ClamAV in Docker"]
  Validator --> Analysis["Python estimators and diagnostics"]
  CSV["Authorized local datasets"] --> Analysis
  Registry["Reviewed closure notices"] --> Analysis
  Analysis --> Site
```

The data model describes relationships among files and in-memory records.

```mermaid
erDiagram
  EXCHANGE ||--o{ CALENDAR_DAY : defines
  EXCHANGE ||--o{ CLOSURE_EPISODE : experiences
  CLOSURE_EPISODE ||--|{ CLOSURE_DAY : groups
  CALENDAR_DAY ||--o| VOLUME_OBSERVATION : has
  CALENDAR_DAY ||--o| CLOSURE_DAY : classifies
  CLOSURE_EPISODE ||--o{ COMPARISON : anchors
  COMPARISON ||--o{ DIAGNOSTIC : records

  CALENDAR_DAY {
    string exchange
    date trading_date
    boolean is_open
  }
  VOLUME_OBSERVATION {
    string exchange
    date trading_date
    float volume_shares
  }
  CLOSURE_EPISODE {
    string exchange
    date first_closed
    date last_closed
    date announced_on
    string kind
  }
  COMPARISON {
    string episode
    string method
    int horizon
    float estimate
  }
```

The repository includes reviewed closure notices and synthetic inputs. Supply authorized
observations and verified local trading calendars for empirical replication. [Data guide](https://github.com/ahmershahdev/closureimpact/blob/main/docs/market-panel.md)
