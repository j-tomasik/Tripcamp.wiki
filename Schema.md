# Postgres Database Schema

**`Users`**

| Column Name  | Data Type  | Details  |   
|---|---|---|  
| `id`  | integer  | not null, primary key  |   
| `firstname`  | string  | not null  |  
| `lastname`  | string  | not null  |   
| `email`  | string  | not null, unique, indexed  |   
| `zipcode`  | integer  | not null  |  
| `bookings`  | array  | not null  |  
| `password_digest`  | string  | not null  |   
| `session_token`  | string  | not null, unique, indexed  |  
| `created_at`  | datetime  | not null  |  
| `updated_at`  | datetime  | not null  | 

- index on email, unique: true
- index on session_token, unique: true

**`Spots`**
| Column Name   | Data Type  | Details  |   
|---|---|---|
| `id`   | integer  | not null, primary key  |  
| `name`  | text  | not null  |  
| `description`  | text  | not null  |  
| `longitude`  | float  | not null  |   
| `latitude`  | float  | not null  |   
| `spot_type`  | string  | not null  |  
| `details`  | hash  | not null  |   
| `activities`  | array  | optional  |  
| `created_at`  | datetime  | not null  |  
| `updated_at`  | datetime  | not null  | 

**`Reviews`**

| Column Name   | Data Type  | Details  |   
|---|---|---|
| `id`  | integer  | not null, primary key  |   
| `title`  | string  | not null  |  
| `body`  | string  | not null  |   
| `recommended`  | boolean  | not null  |   
| `author_id`  | integer  | not null, foreign_key, indexed  |  
| `spot_id`  | integer  | not null, foreign_key, indexed  |  
| `password_digest`  | string  | not null  |   
| `created_at`  | datetime  | not null  |  
| `updated_at`  | datetime  | not null  | 

- author_id references users
- spot_id references spots
- index on author_id and spot_id

**`Bookings`**

|Column Name   | Data Type  | Details  |   
|---|---|---|
| `id`  | integer  | not null, primary_key  |   
| `start_date`  | date  | not null  |  
| `end_date`  | date  | not null  |   
| `user_id`  | integer  | not null, foreign_key, indexed  |   
| `spot_id`  | integer  | not null, foreign_key, indexed  |  
| `created_at`  | datetime  | not null  |  
| `updated_at`  | datetime  | not null  |   

- user_id references users
- spot_id references spots
- index on user_id and spot_id
