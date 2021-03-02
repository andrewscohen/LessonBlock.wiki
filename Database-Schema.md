![CurrApp (2)](https://user-images.githubusercontent.com/67562159/109718149-f4e4f300-7b74-11eb-9206-6da238995656.png)



## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, PK     |
| `username`        | string    | not null, unique |
| `email`           | string    | not null, unique |
| `hashed_password`  | string.binary    | not null                  |
| `is_instructor`  | boolean    | not null                  |

-   SQLAlchemy `belongsToMany` `Courses` association


## `Courses`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK                   |
| `name`               | string    | not null                       |
| `description`        | textarea  | not null                       |
| `category`           | string    | not null                       |
| `user_id`            | integer   | not null, FK


- `user_id` references `Users` table
-  SQLAlchemy `belongsToMany` `Users` association
-  SQLAlchemy `hasMany` `Sections` association

## `Sections`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK                   |
| `title`              | string    | not null                       |
| `is_complete`        | boolean   | not null                       |
| `course_id`          | integer   | not null, FK                   |

- `course_id` references `Courses` table
-  SQLAlchemy `hasOne` `Course` association
-  SQLAlchemy `hasOne` `Quiz` association
-  SQLAlchemy `hasMany` `Lessons` association

## `Lessons`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK                   |
| `title`              | string    | not null                       |
| `content_media_type` | string    | not null                       | 
| `content`            | string    | not null                       | 
| `content`            | string    | not null                       |
| `is_complete`        | boolean   | not null                       |
| `section_id          | integer   | not null, FK                   | 

- `section_id` references `Sections` table
-  SQLAlchemy `hasOne` `Sections` association

## `Quizzes`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK                   |
| `title`              | string    | not null                       |
| `user_score`         | integer   |                                |
| `is_complete`        | boolean   | not null                       |
| `section_id          | integer   | not null, FK                   | 

- `section_id` references `Sections` table
-  SQLAlchemy `hasOne` `Sections` association
-  SQLAlchemy `hasMany` `Quiz_Questions` association

## `Quiz_Questions`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, PK                   |
| `question`           | textarea  | not null                       |
| `answer_1`           | boolean   | not null                       |
| `answer_2`           | boolean   | not null                       |
| `answer_3`           | boolean   |                                |
| `answer_4`           | boolean   |                                |
| `quiz_id             | integer   | not null, FK                   | 

- `quiz_id` references `Quizzes` table
-  SQLAlchemy `hasOne` `Quiz` association




