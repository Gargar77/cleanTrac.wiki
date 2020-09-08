
# Postgres Database Schema

***

## companies

***
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| name | string | not null |
| website | string | |
| created_at | datetime | not null |
| updated_at | datetime | not null |
## users

***
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
|company_id | integer | not null, foreign key|
| email | string | not null,indexed |
| password_digest | string | not null|
|session_token| string | not null, indexed |
|role| string | not null|
| created_at | string | not null |
| updated_at | string | not null |

## accounts

***
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null |
| company_id | integer | not null, foreign key |


