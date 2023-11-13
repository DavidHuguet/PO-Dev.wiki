```mermaid
erDiagram
    bi_temp-campaign {
     uuid id PK " NOT NULL"
	 text locomotion
     boolean isaidriven
     text remark
	 uuid id_ref_user_fk FK
	 text riverside
	 uuid id_ref_model_fk FK
	 timestamp start_date " without time zone"
	 timestamp end_date " without time zone"
	 public-geometry start_point
	 public-geometry end_point
	 integer avg_speed
    interval duration
    double start_point_distance_sea "precision"
	 double end_point_distance_sea "precision"
	 integer trash_count
	 numeric trash_per_km
	 timestamp createdon " without time zone"
	 double distance "precision"
	 public-geometry the_geom
	}
	 bi_temp-campaign_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_campaign_fk FK
	 numeric distance
	 public-geometry the_geom
	 timestamp createdon " without time zone"
	 integer id_ref_river_fk FK " NOT NULL"
	 integer trash_count
	 numeric trash_per_km
	}
	 bi_temp-pipelines {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid campaign_id " NOT NULL"
	 boolean campaign_has_been_computed
	 boolean river_has_been_computed
	}
	 bi_temp-river {
	 integer id PK " NOT NULL"
	 text name
	 public-geometry the_geom
	 double count_trash "precision"
	 double distance_monitored "precision"
	 public-geometry the_geom_monitored
	 numeric trash_per_km
	 timestamp createdon " without time zone"
	 integer importance
	 integer nb_campaign
	}
	 bi_temp-segment {
	 integer id PK " NOT NULL"
	 integer importance
	 double count_trash "precision"
	 double distance_monitored "precision"
	 public-geometry the_geom_monitored
	 numeric trash_per_km
	 integer nb_campaign
	 public-geometry the_geom
	 timestamp createdon " without time zone"
	 double count_trash_river "precision"
	 double distance_monitored_river "precision"
	 integer nb_campaign_river
	 numeric trash_per_km_river
	}
	 bi_temp-trajectory_point {
	 uuid id PK
	 public-geometry the_geom
	 uuid id_ref_campaign_fk FK
	 double elevation "precision"
	 double distance "precision"
	 interval time_diff
	 timestamp time " without time zone"
	 double speed "precision"
	 double lat "precision"
	 double lon "precision"
	 timestamp createdon " without time zone"
	}
	 bi_temp-trajectory_point_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trajectory_point_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon " without time zone"
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom
	 timestamp time " without time zone"
	}
	 bi_temp-trash {
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 public-geometry the_geom
	 double elevation "precision"
	 integer id_ref_trash_type_fk FK " NOT NULL"
	 uuid id_ref_model_fk FK
	 uuid id_ref_media_fk FK
	 timestamp time " without time zone"
	 double lat "precision"
	 double lon "precision"
	 text municipality_name
	 text municipality_code
	 text department_name
	 text department_code
	 text state_code
	 text state_name
	 text country_code
	 text country_name
	 timestamp createdon " without time zone"
	}
	 bi_temp-trash_river {
	 integer id PK " NOT NULL"
	 uuid id_ref_trash_fk FK " NOT NULL"
	 uuid id_ref_campaign_fk FK " NOT NULL"
	 integer id_ref_river_fk FK " NOT NULL"
	 timestamp createdon " without time zone"
	 integer id_ref_segment_fk FK " DEFAULT 0 NOT NULL"
	 public-geometry the_geom
	}

	