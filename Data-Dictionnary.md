```mermaid
---
title: Schemas tutu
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
	bi-campaign {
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
	bi-campaign_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_campaign_fk FK ""
	 numeric distance  ""
	 public-geometry the_geom  ""
	 timestamp createdon  " without time zone"
	 jsonb feature_collection  ""
	 integer id_ref_river_fk FK " NOT NULL"
	 integer trash_count  ""
	 numeric trash_per_km  ""
	 boolean disabled  ""
	}
	bi-river {
	 integer id PK " NOT NULL"
	 text name  ""
	 public-geometry the_geom  ""
	 double count_trash  " precision"
	 double distance_monitored  " precision"
	 public-geometry the_geom_monitored  ""
	 numeric trash_per_km  ""
	 timestamp createdon  " without time zone"
	 jsonb feature_collection  ""
	 integer importance  ""
	 integer nb_campaign  ""
	}
	bi-segment {
	 integer id PK " NOT NULL"
	 integer importance  ""
	 double count_trash  " precision"
	 double distance_monitored  " precision"
	 public-geometry the_geom_monitored  ""
	 numeric trash_per_km  ""
	 integer nb_campaign  ""
	 public-geometry the_geom  ""
	 jsonb feature_collection  ""
	 timestamp createdon  " without time zone"
	 double count_trash_river  " precision"
	 double distance_monitored_river  " precision"
	 integer nb_campaign_river  ""
	 numeric trash_per_km_river  ""
	}
	bi-trajectory_point {
	 uuid id PK ""
	 public-geometry the_geom  ""
	 uuid id_ref_campaign_fk FK ""
	 double elevation  " precision"
	 double distance  " precision"
	 interval time_diff  ""
	 timestamp time  " without time zone"
	 double speed  " precision"
	 double lat  " precision"
	 double lon  " precision"
	 timestamp createdon  " without time zone"
	}
	bi-trajectory_point_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trajectory_point_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon  " without time zone"
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom  ""
	 timestamp time  " without time zone"
	}
	bi-trash {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 public-geometry the_geom  ""
	 double elevation  " precision"
	 integer id_ref_trash_type_fk FK " NOT NULL"
	 double precision  " precision"
	 uuid id_ref_model_fk FK ""
	 uuid id_ref_image_fk FK ""
	 timestamp time  " without time zone"
	 double lat  " precision"
	 double lon  " precision"
	 text municipality_name  ""
	 text municipality_code  ""
	 text department_name  ""
	 text department_code  ""
	 text state_code  ""
	 text state_name  ""
	 text country_code  ""
	 text country_name  ""
	 timestamp createdon  " without time zone"
	}
	bi-trash_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trash_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon  " without time zone"
	 jsonb feature_collection  ""
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom  ""
	}
	bi-campaign }|--|{ bi-user : id_ref_user_fk
	bi-campaign }|--|{ bi-model : id_ref_model_fk
	bi-campaign_river }|--|{ bi-campaign : id_ref_campaign_fk
	bi-campaign_river }|--|{ bi-river : id_ref_river_fk
	bi-trajectory_point }|--|{ bi-campaign : id_ref_campaign_fk
	bi-trajectory_point_river }|--|{ bi-trajectory_point : id_ref_trajectory_point_fk
	bi-trajectory_point_river }|--|{ bi-campaign : id_ref_campaign_fk
	bi-trajectory_point_river }|--|{ bi-river : id_ref_river_fk
	bi-trajectory_point_river }|--|{ bi-segment : id_ref_segment_fk
	bi-trash }|--|{ bi-campaign : id_ref_campaign_fk
	bi-trash }|--|{ bi-trash_type : id_ref_trash_type_fk
	bi-trash }|--|{ bi-model : id_ref_model_fk
	bi-trash }|--|{ bi-image : id_ref_image_fk
	bi-trash_river }|--|{ bi-trash : id_ref_trash_fk
	bi-trash_river }|--|{ bi-campaign : id_ref_campaign_fk
	bi-trash_river }|--|{ bi-river : id_ref_river_fk
	bi-trash_river }|--|{ bi-segment : id_ref_segment_fk
```
