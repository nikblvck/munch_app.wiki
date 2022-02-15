Database Schema 

![Database Schema](https://res.cloudinary.com/bigtechnik/image/upload/v1644944670/munch/Image_2-15-22_at_9.03_AM_kiw5rh.jpg)

Users Table

| Column Name     | Data Type    | Constraints      |
|-----------------|--------------|------------------|
| id              | int          | pk, not null     |
| first_name      | varchar(50)  | not null         |
| last_name       | varchar(50)  | not null         |
| email           | varchar      | unique, not null |
| username        | varchar(30)  | unique, not null |
| is_admin        | boolean      | not null         |
| hashed_password | varchar(255) | not null         |
| created_at      | date         | not null         |
| updated_at      | date         | not null         |


Posts Table
| Column Name | Data Type    | Constraints      |
|-------------|--------------|------------------|
| id          | int          | pk, not null     |
| user_id     | int          | not null         |
| caption     | varchar(255) | not null         |
| created_at  | date         | not null         |
| updated_at  | date         | not null         |
| category_id | int          |                  |


FOREIGN KEY CONSTRAINTS: <br>
"Posts_user_id_fkey" <br>
FOREIGN KEY("user_id") <br>
REFERENCES "Users"(id) <br>

Images Table 
| Column Name | Data Type    | Constraints      |
|-------------|--------------|------------------|
| id          | int          | pk, not null     |
| image_url   | varchar      | not null         |
| post_id     | int          | not null         |


FOREIGN KEY CONSTRAINTS: <br>
"Images_post_id_fkey" <br>
FOREIGN KEY("post_id") <br>
REFERENCES "Posts"(id) <br>
Comments Table

| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | int       | pk, not null |
| user_id     | int       | not null     |
| post_id     | int       | not null     |
| content     | text      | not null     |



FOREIGN KEY CONSTRAINTS: <br>
"Comments_user_id_fkey" <br>
FOREIGN KEY("user_id") <br>
REFERENCES "Users"(id) <br>
"Comments_post_id_fkey" <br>
FOREIGN KEY("post_id") <br>
REFERENCES "Posts"(id) <br>



Likes Table 

| Column Name | Data Type | Constraints  |
|-------------|-----------|--------------|
| id          | int       | pk, not null |
| user_id     | int       | not null     |
| post_id     | int       | not null     |

FOREIGN KEY CONSTRAINTS: <br>
"Likes_user_id_fkey" <br>
FOREIGN KEY("user_id") <br>
REFERENCES "Users"(id) <br>
"Likes_post_id_fkey" <br>
FOREIGN KEY("post_id")<br>
REFERENCES "Posts"(id)<br>