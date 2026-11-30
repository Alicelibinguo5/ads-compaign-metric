# Ads Campaign Metric: Architecture Diagrams

Diagrams of the code on branch `main` at commit `0dac109`.
They show the design the code describes. Only the Kafka part runs today: the Flink job is never started and the Iceberg tables are never created, so nothing reaches Iceberg yet. Dashed lines are links that are not connected at all.

## 1. Architecture and data flow

Ad events (impression, click, conversion, install, purchase) are sent as JSON to the Kafka topic `campaign_events`. A PyFlink job is designed to read them, count them per campaign in 5-minute windows, and write raw events and window metrics to Iceberg tables on S3; this part does not run yet. The Superset dashboard reads PostgreSQL, which is filled by a sample-data SQL script, not by the pipeline.

```mermaid
flowchart LR
    subgraph Ingest
        P["Event producer<br/>(Python, JSON)"]
    end
    subgraph Kafka
        T[("campaign_events<br/>3 partitions")]
        D[("dead_letter_queue")]
    end
    subgraph Flink["Flink job (PyFlink)"]
        F1["Parse and validate"]
        F2["Key by campaign<br/>5-min window"]
        F3["Count events<br/>CTR, CVR, CPM"]
    end
    subgraph Lake["Iceberg on S3"]
        E[("campaign_events")]
        M[("campaign_metrics")]
    end
    subgraph Serve
        PG[("PostgreSQL<br/>sample data")]
        S["Superset<br/>dashboard"]
    end

    P --> T --> F1 --> F2 --> F3 --> M
    F1 --> E
    P -.->|"failed events<br/>(not wired)"| D
    PG --> S
    M -.->|"not connected"| S
```

## 2. One event, end to end

This is the path a single click event is meant to take. Steps 1 and 2 work today; steps 3 to 7 are the planned Flink path, which does not run yet. In the design, the event is stored twice: once as a raw row, and once inside the window total for its campaign.

```mermaid
sequenceDiagram
    autonumber
    participant App as App / producer
    participant K as Kafka
    participant F as Flink job
    participant I as Iceberg (S3)
    participant S as Superset

    App->>K: send JSON to campaign_events (key = event_id)
    K-->>App: ack (acks=all)
    K->>F: read from earliest offset
    F->>F: check event_id, user_id, campaign_id, event_type
    F->>I: insert raw row into campaign_events
    F->>F: add to campaign's 5-min window
    F->>I: at window end, insert row into campaign_metrics
    S->>S: chart reads PostgreSQL tables
    Note over I,S: No link from Iceberg to Superset yet
```

## 3. How the metrics are computed

The window aggregator in `src/flink/streaming_pipeline.py` is written to count each event type and add up revenue, then compute three rates when the window closes, each guarded against divide-by-zero. Note that CPM here uses revenue, not ad spend.

```mermaid
flowchart TD
    A["Event in window"] --> B{"event_type?"}
    B -->|impression| C1["impressions + 1"]
    B -->|click| C2["clicks + 1"]
    B -->|conversion| C3["conversions + 1"]
    B -->|install| C4["installs + 1"]
    B -->|purchase| C5["purchases + 1"]
    C1 & C2 & C3 & C4 & C5 --> R["revenue + event revenue"]
    R --> W["Window closes"]
    W --> M1["CTR % = clicks / impressions x 100"]
    W --> M2["CVR % = conversions / clicks x 100"]
    W --> M3["CPM = revenue / impressions x 1000"]
    M1 & M2 & M3 --> OUT[("campaign_metrics row")]
```

## 4. Local services (docker-compose)

`docker-compose.yml` defines seven containers. Iceberg data is meant to live in an AWS S3 bucket set in `.env`, not in a container.

```mermaid
flowchart LR
    subgraph Docker["docker-compose"]
        ZK["zookeeper<br/>:2181"]
        KF["kafka<br/>:9092"]
        KUI["kafka-ui<br/>:8082"]
        JM["flink-jobmanager<br/>:8081"]
        TM["flink-taskmanager<br/>2 slots"]
        PG[("postgres<br/>:5432")]
        SS["superset<br/>:8088"]
    end
    S3[("AWS S3<br/>Iceberg warehouse")]

    KF --> ZK
    KUI --> KF
    TM --> JM
    SS --> PG
    TM -.-> S3
```
