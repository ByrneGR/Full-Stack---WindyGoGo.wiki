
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
| location | string  | not null |
| title  | string  | not null |
| description | string  | not null |
| duration | integer  | not null |
| perk_id | integer | unique, indexed, not null |
| user_id | integer | unique, indexed, not null |
| individual? | boolean | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

**Perks/Rewards**
| Column Name  | Data Type | Details |
| ------------- | ------------- | ------------ |
| id  | integer  | not null, primary key |
| title  | string  | not null |
| included_items | string  | not null |
| price | integer  | not null |
| retail_price | integer  | not null |
| quantity_available | integer | not null |
| campaign_id | integer | unique, indexed, not null |
| visible? | boolean | not null |
| delivery_date | date  |  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

