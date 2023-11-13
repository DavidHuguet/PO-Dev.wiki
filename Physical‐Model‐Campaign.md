```mermaid
erDiagram
	campaign-campaign{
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
	campaign-media{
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
	campaign-model{
	 uuid id PK " DEFAULT public-uuid_generate_v4 NOT NULL"
	 integer version  ""
	 timestamp createdon  " without time zone"
	}
	campaign-trajectory_point{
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
	campaign-trash{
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
	campaign-trash_type{
	 integer id PK " NOT NULL"
	 text name  ""
	}
	campaign-user{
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
	campaign-user }|--|{ campaign-user : id_ref_user_fk
	campaign-user }|--|{ campaign-model : id_ref_model_fk
	campaign-user }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-user }|--|{ campaign-trajectory_points : id_ref_trajectory_points_fk
	campaign-user }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-user }|--|{ campaign-campaign : id_ref_campaign_fk
	campaign-user }|--|{ campaign-trash_type : id_ref_trash_type_fk
	campaign-user }|--|{ campaign-model : id_ref_model_fk
	campaign-user }|--|{ campaign-image : id_ref_image_fk
```