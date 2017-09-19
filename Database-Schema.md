# Users
	
Column Name | Data Type | Details |
------------|-----------|---------|
Id | integer | Null: False, Primary Key |
Username | string | Null: False
Email | string | Null: False
Password_Digest | string | Null: False
session_token | string | Null: False, Unique: True, Indexed
TimeStamps | datetime | Null: False

# Projects
Column Name | Data Type | Details |
------------|-----------|---------|
id | integer | null: false, Primary Key
project_leader_id | integer | null: false
team_id | integer | null: false
name | string | null: false
description | text |
timestamps | datetime | null: false, indexed

# Teams
Column Name | Data Type | Details |
------------|-----------|---------|
user_id | integer | null: false
name | string | null: false, indexed
department | string | null: false
timestamps | datetime | null: false

# Tasks
Column Name | Data Type | Details |
------------|-----------|---------|
user_id | integer | null: false, indexed
project_id | integer | null: false, indexed
name | string | null: false, indexed
description | text | 
timestamps | datetime | null: false
completed | boolean | null: false

# Team Members
Column Name | Data Type | Details |
------------|-----------|---------|
team_id | integer| null: false, indexed
user_id | integer | null: false, indexed
timestamps | integer | null: false

