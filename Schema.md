`Users` 

|Column Name | Data Type | Details |
|------------| --------- | ------- |
|id          |	integer  | not null primary key, indexed|
|first_name  |	string   | not null|
|last_name   |	string	 | not null|
|email	     |  string	 | not null, unique|
|password_digest| string | not null|
|session_token|	string   | not null, unique|
