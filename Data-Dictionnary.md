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
erDiagram
	bi-campaign{
	 uuid id PK " NOT NULL"
	 text locomotion  ""
	 boolean isaidriven  ""
	 text remark  ""
	 uuid id_ref_user_fk FK ""
	 text riverside  ""
	 uuid id_ref_model_fk FK ""
	 timestamp start_date  " without time zone"
	 timestamp end_date  " without time zone"
	 public-geometry start_point  ""
	 public-geometry end_point  ""
	 integer avg_speed  ""
	 interval duration  ""
	 integer trash_count  ""
	 numeric trash_per_km  ""
	 timestamp createdon  " without time zone"
	 double distance  " precision"
	 public-geometry the_geom  ""
	}
bi-trash_river }|--|{ bi-user : id_ref_user_fk
```