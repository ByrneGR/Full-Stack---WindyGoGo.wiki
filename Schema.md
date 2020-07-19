
**Users**
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| email | string  | unique, indexed, not null |
| password_digest  | string  | unique, indexed, not null |
| session_token | string  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

**Campaigns**

| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| location | string  | unique, indexed, not null |
| title  | string  | unique, indexed, not null |
| description | string  | not null |
| duration | integer  | not null |
| perk_id | integer | indexed, not null |
| user_id | integer | indexed, not null |
| individual? | boolean | |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |





