```mermaid
erDiagram
	logs-bi{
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
	logs-etl{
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