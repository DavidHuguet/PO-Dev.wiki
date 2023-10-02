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
title: Schema bi
---
```