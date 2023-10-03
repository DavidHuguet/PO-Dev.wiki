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
```mermaid
---
title: Schema bi_temp
---
erDiagram
	bi_temp-campaign {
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
	 double start_point_distance_sea  " precision"
	 double end_point_distance_sea  " precision"
	 integer trash_count  ""
	 numeric trash_per_km  ""
	 timestamp createdon  " without time zone"
	 double distance  " precision"
	 public-geometry the_geom  ""
	}
	bi_temp-campaign_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_campaign_fk FK ""
	 numeric distance  ""
	 public-geometry the_geom  ""
	 timestamp createdon  " without time zone"
	 integer id_ref_river_fk FK " NOT NULL"
	 integer trash_count  ""
	 numeric trash_per_km  ""
	}
	bi_temp-pipelines {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid campaign_id  " NOT NULL"
	 boolean campaign_has_been_computed  ""
	 boolean river_has_been_computed  ""
	}
	bi_temp-river {
	 integer id PK " NOT NULL"
	 text name  ""
	 public-geometry the_geom  ""
	 double count_trash  " precision"
	 double distance_monitored  " precision"
	 public-geometry the_geom_monitored  ""
	 numeric trash_per_km  ""
	 timestamp createdon  " without time zone"
	 integer importance  ""
	 integer nb_campaign  ""
	}
	bi_temp-segment {
	 integer id PK " NOT NULL"
	 integer importance  ""
	 double count_trash  " precision"
	 double distance_monitored  " precision"
	 public-geometry the_geom_monitored  ""
	 numeric trash_per_km  ""
	 integer nb_campaign  ""
	 public-geometry the_geom  ""
	 timestamp createdon  " without time zone"
	 double count_trash_river  " precision"
	 double distance_monitored_river  " precision"
	 integer nb_campaign_river  ""
	 numeric trash_per_km_river  ""
	}
	bi_temp-trajectory_point {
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
	bi_temp-trajectory_point_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trajectory_point_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon  " without time zone"
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom  ""
	 timestamp time  " without time zone"
	}
	bi_temp-trash {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 public-geometry the_geom  ""
	 double elevation  " precision"
	 integer id_ref_trash_type_fk FK " NOT NULL"
	 double precision  " precision"
	 uuid id_ref_model_fk FK ""
	 uuid id_ref_media_fk FK ""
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
	bi_temp-trash_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trash_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon  " without time zone"
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom  ""
	}
	bi_temp-campaign }|--|{ bi_temp-user : id_ref_user_fk
	bi_temp-campaign }|--|{ bi_temp-model : id_ref_model_fk
	bi_temp-campaign_river }|--|{ bi_temp-campaign : id_ref_campaign_fk
	bi_temp-campaign_river }|--|{ bi_temp-river : id_ref_river_fk
	bi_temp-trajectory_point }|--|{ bi_temp-campaign : id_ref_campaign_fk
	bi_temp-trajectory_point_river }|--|{ bi_temp-trajectory_point : id_ref_trajectory_point_fk
	bi_temp-trajectory_point_river }|--|{ bi_temp-campaign : id_ref_campaign_fk
	bi_temp-trajectory_point_river }|--|{ bi_temp-river : id_ref_river_fk
	bi_temp-trajectory_point_river }|--|{ bi_temp-segment : id_ref_segment_fk
	bi_temp-trash }|--|{ bi_temp-campaign : id_ref_campaign_fk
	bi_temp-trash }|--|{ bi_temp-trash_type : id_ref_trash_type_fk
	bi_temp-trash }|--|{ bi_temp-model : id_ref_model_fk
	bi_temp-trash }|--|{ bi_temp-media : id_ref_media_fk
	bi_temp-trash_river }|--|{ bi_temp-trash : id_ref_trash_fk
	bi_temp-trash_river }|--|{ bi_temp-campaign : id_ref_campaign_fk
	bi_temp-trash_river }|--|{ bi_temp-river : id_ref_river_fk
	bi_temp-trash_river }|--|{ bi_temp-segment : id_ref_segment_fk
```
```mermaid
---
title: Schema campaign
---
erDiagram
	campaign-campaign {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 text locomotion  " NOT NULL"
	 boolean isaidriven  ""
	 text remark  ""
	 uuid id_ref_user_fk FK ""
	 text riverside  ""
	 uuid id_ref_model_fk FK ""
	 timestamp createdon  " without time zone"
	 boolean has_been_computed  ""
	}
	campaign-media {
	 uuid id PK " NOT NULL"
	 text filename  " NOT NULL"
	 text blob_url  " NOT NULL"
	 text createdby  " NOT NULL"
	 bit1 isdeleted  " NOT NULL"
	 uuid id_ref_campaign_fk FK ""
	 uuid id_ref_trajectory_points_fk FK ""
	 timestamp time  " without time zone"
	 timestamp createdon  " without time zone"
	}
	campaign-model {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 integer version  ""
	 timestamp createdon  " without time zone"
	}
	campaign-trajectory_point {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 public-geometry the_geom  ""
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 double elevation  " precision"
	 timestamp time  " without time zone"
	 double speed  " precision"
	 double lat  " precision"
	 double lon  " precision"
	 timestamp createdon  " without time zone"
	}
	campaign-trash {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 public-geometry the_geom  ""
	 double elevation  " precision"
	 integer id_ref_trash_type_fk FK " NOT NULL"
	 double precision  " precision"
	 uuid id_ref_model_fk FK ""
	 uuid id_ref_image_fk FK ""
	 timestamp time  " without time zone"
	 timestamp createdon  " without time zone"
	 jsonb frame_2_box  ""
	}
	campaign-trash_type {
	 integer id PK " NOT NULL"
	 text name  ""
	}
	campaign-user {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 text firstname  ""
	 text lastname  ""
	 text email  " NOT NULL"
	 boolean emailconfirmed  " NOT NULL"
	 text passwordhash  ""
	 date yearofbirth  ""
	 text experience  ""
	 boolean isdeleted  " NOT NULL"
	 timestamp createdon  " without time zone"
	 timestamp lastloggedon  " without time zone"
	 text nickname  ""
	 timestamp cguvalidateddate  " with time zone"
	}
	campaign-campaign }|--|{ campaign-user : id_ref_user_fk
	campaign-campaign }|--|{ campaign-model : id_ref_model_fk
	campaign-media }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-media }|--|{ campaign-trajectory_points : id_ref_trajectory_points_fk
	campaign-trajectory_point }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-trash }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-trash }|--|{ campaign-trash_type : id_ref_trash_type_fk
	campaign-trash }|--|{ campaign-model : id_ref_model_fk
	campaign-trash }|--|{ campaign-image : id_ref_image_fk
```
```mermaid
---
title: Schema label
---
erDiagram
	label-bounding_boxes {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_creator_fk FK " NOT NULL"
	 timestamp createdon  " without time zone NOT NULL"
	 integer id_ref_trash_type_fk FK " NOT NULL"
	 uuid id_ref_images_for_labelling  " NOT NULL"
	 integer location_x  " NOT NULL"
	 integer location_y  " NOT NULL"
	 integer width  " NOT NULL"
	 integer height  " NOT NULL"
	}
	label-images_for_labelling {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_creator_fk FK " NOT NULL"
	 timestamp createdon  " without time zone NOT NULL"
	 text filename  ""
	 text view  ""
	 text image_quality  ""
	 text context  ""
	 text container_url  ""
	 text blob_name  ""
	}
	label-bounding_boxes }|--|{ label-id_creator : id_creator_fk
	label-bounding_boxes }|--|{ label-trash_type : id_ref_trash_type_fk
	label-images_for_labelling }|--|{ label-id_creator : id_creator_fk
```
```mermaid
---
title: Schema logs
---
erDiagram
	logs-bi {
	 uuid id PK " NOT NULL"
	 uuid campaign_id  " NOT NULL"
	 date initiated_on  " NOT NULL"
	 date finished_on  " NOT NULL"
	 double elapsed_time  " precision"
	 text status  " DEFAULT 'HARD_FAIL'::text NOT NULL"
	 text reason  ""
	 text script_version  ""
	 text failed_step  ""
	}
	logs-etl {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid campaign_id  " NOT NULL"
	 uuid media_id  " NOT NULL"
	 text media_name  " NOT NULL"
	 date initiated_on  " NOT NULL"
	 date finished_on  " NOT NULL"
	 double elapsed_time  " precision"
	 text status  " DEFAULT 'HARD_FAIL'::text NOT NULL"
	 text reason  ""
	 text script_version  ""
	 text container  ""
	}
```
```mermaid
---
title: Schema public
---
erDiagram
	public-__EFMigrationsHistory {
	 character MigrationId  " varying150 NOT NULL"
	 character ProductVersion  " varying32 NOT NULL"
	}
	public-test {
	 integer b  ""
	}
	public-test2 {
	 text b  ""
	}
```
```mermaid
---
title: Schema referential
---
erDiagram
	referential-basin {
	 text basin_id  " NOT NULL"
	 integer fec_count  " NOT NULL"
	 text basin_name  ""
	 text country_code  ""
	 public-geometry the_geom  ""
	 jsonb feature_collection  ""
	 double area_square_km  " precision NOT NULL"
	 public-geometry the_geom_bb  ""
	}
	referential-country {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 timestamp createdon  " without time zone"
	 jsonb feature_collection  ""
	}
	referential-department {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 text id_source  ""
	 integer id_ref_state_fk FK ""
	 timestamp createdon  " without time zone"
	}
	referential-limits_land_sea {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 text id_source  ""
	 text nature  ""
	 text origine  ""
	 text code_hydro  ""
	 integer id_ref_country_fk FK ""
	 timestamp createdon  " without time zone"
	}
	referential-municipality {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 text id_source  ""
	 integer id_ref_department_fk FK ""
	 timestamp createdon  " without time zone"
	}
	referential-river {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 text nature  ""
	 integer importance  ""
	 text origine  ""
	 text code_hydro  ""
	 integer id_ref_country_fk FK ""
	 text bras  ""
	 timestamp createdon  " without time zone"
	 jsonb feature_collection  ""
	 text length  ""
	}
	referential-segment {
	 integer id PK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 numeric length  ""
	 text code  ""
	 text nature  ""
	 integer importance  ""
	 integer strahler_rank  ""
	 text origine  ""
	 text code_hydro  ""
	 integer id_ref_country_fk FK ""
	 text bras  ""
	 timestamp createdon  " without time zone"
	}
	referential-state {
	 integer id PK " NOT NULL"
	 public-geometry the_geom  " NOT NULL"
	 text code  ""
	 text name  ""
	 text id_source  ""
	 integer id_ref_country_fk FK ""
	 timestamp createdon  " without time zone"
	}
	referential-department }|--|{ referential-state : id_ref_state_fk
	referential-limits_land_sea }|--|{ referential-country : id_ref_country_fk
	referential-municipality }|--|{ referential-department : id_ref_department_fk
	referential-river }|--|{ referential-country : id_ref_country_fk
	referential-segment }|--|{ referential-river : id_ref_river_fk
	referential-segment }|--|{ referential-country : id_ref_country_fk
	referential-state }|--|{ referential-country : id_ref_country_fk
```
