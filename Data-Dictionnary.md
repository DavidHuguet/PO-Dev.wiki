```mermaid
---
title: Schemas
---
flowchart TD
    campaign[(campaign)]
    logs[(logs)]
    bi[(bi)]
    bi.temp[(bi.temp)]
    referential[(referential)]
 
    MobileApp-->|API|campaign
    ETL<-->campaign
    referential-->ETL
    ETL-->bi
    ETL-->logs
    ETL<-->bi.temp
    label[(label)]
    bi-->IA
    label-->IA
```

```mermaid
---
title: Schema BI
---
erDiagram
    USER ||--o{ CAMPAIGN : makes
    CAMPAIGN ||--o{ TRAJECTORY_POINT : reaches
    CAMPAIGN ||--o{ TRASH : identifies
    CAMPAIGN_RIVER }|..|{  CAMPAIGN : refers-to
    CAMPAIGN_RIVER ||--o{ RIVER : inspects
    TRASH_RIVER }|..|{  CAMPAIGN : xxx
    TRASH_RIVER }|..|{  TRASH : xxx
    TRASH_RIVER }|..|{  RIVER : xxx
    TRASH_RIVER }|..|{  SEGMENT : xxx
    TRAJECTORY_POINTS_RIVER }|..|{  TRAJECTORY_POINT : xxx
    TRAJECTORY_POINTS_RIVER }|..|{  CAMPAIGN : xxx
    TRAJECTORY_POINTS_RIVER }|..|{  RIVER : xxx
    TRAJECTORY_POINTS_RIVER }|..|{  SEGMENT : xxx  
    PIPELINES ||--o{ CAMPAIGN : computed
    PIPELINE_TO_COMPUTE ||--o{ CAMPAIGN : will-compute


   



```