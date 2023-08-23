

```mermaid
---
title: Schema BI
---
erDiagram
    CAMPAIGN ||--o{ TRAJECTORY_POINTS : reaches
    CAMPAIGN {
        uuid id
    }
    
    TRAJECTORY_POINTS {
        uuid id
        uuid id_ref_campaign_fk
    }
    CAMPAIGN ||--o{ TRASH : identifies
    TRASH {
        uuid id
        uuid id_ref_campaign_fk
    }
    CAMPAIGN_RIVER {
        uuid id
    }
    TRAJECTORY_POINTS_RIVER {
        uuid id
    }
    TRASH_RIVER {
        uuid id
    }

```