---
title: Schema bi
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
