**users**


| Users          	|           	|                          	|
|-------------------	|-----------	|--------------------------	|
| **Column Name**       | **Data Type** | **Details**                 	|
| `email`           	| string    	| not null, unique 	        |
| `password_digest` 	| string    	| not null, indexed,unique 	|
| `session_token`   	| string    	| not null, indexed,unique 	|
| `id`              	| integer   	| not null, primary key    	|
| `username`            | string        | not null, indexed,unique      |
| `first_name`          | string        | not null                      |
| `last_name`           | string        | not null                      |
| `city`                | string       | not null                      |

* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many reviews
* has_one reservations


**restaurant**

| Restaurant  	        |           	        |                 	|
|-------------	        |-----------	        |-----------------	|
| **Column Name** 	| **Data Type** 	| **Details**       	|
| `id`                  | integer               | not null              |
| `location`            | string                | not null              |
| `num_of_reviews`      | integer               | not null              |
| `review_id`           | integer               | not null              |
| `description`         | text                  | not null              |
| `rating`              | integer               | not null              |
| `cuisine_type`        | string                | not null              |

* `review_id` references reviews
* `has_many` reviews
* `has_many` reservations
* `location` is the area the restaurant belongs to


**reservations**

| Column name   	| Data type 	| Details                      	|
|---------------	|-----------	|------------------------------	|
| `id`            	| integer   	| not null,primary key         	|
| `restaurant_id` 	| integer   	| not null,indexed,foreign key 	|
| `user_id`       	| integer   	| not null,indexed,foreign key 	|
| `party_size`    	| integer   	| not null                     	|
| `date`          	| datetime  	| not null                     	|
| `created_at`    	| datetime  	| not null                     	|
| `updated_at`    	| datetime  	| not null                     	|

* `restaurant_id` references restaurants
* `user_id` references users
* index on `user_id`
* index on `restaurant_id`
* `belongs_to` restaurant
* `belongs_to` user


**reviews**

| Column name   	| Data type 	| Details                      	|
|---------------	|-----------	|------------------------------	|
| id            	| integer   	| not null,primary key         	|
| restaurant_id 	| integer   	| not null,indexed,foreign key 	|
| user_id       	| integer   	| not null,indexed,foreign key 	|
| comment       	| test      	| not null                     	|
| rating        	| integer   	| not null                     	|
| created_at    	| datetime  	| not null                     	|
| updated_at    	| datetime  	| not null                     	|

* `user_id` references `users`
* `restaurant_id` references restaurants
* index on `user_id`
* index on `restaurant_id`
* `belongs_to` restaurant
* `belongs_to` user

