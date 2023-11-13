```mermaid
erDiagram
	label-bounding_boxes{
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
	label-images_for_labelling{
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
	label-images_for_labelling }|--|{ label-id_creator : id_creator_fk
	label-images_for_labelling }|--|{ label-trash_type : id_ref_trash_type_fk
	label-images_for_labelling }|--|{ label-id_creator : id_creator_fk