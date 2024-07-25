Para este projeto, estamos utilizando um banco de dados relacional MySQL/PostgreSQL (compatibilidade com ambos) + TypeORM para fazer as manipulações, tendo suporte para Typescript.

![image](https://github.com/user-attachments/assets/969508cc-2464-4089-9c70-ca6e9059add4)


```
Enum roles  {
  common
  admin
}

Table users {
  id_user integer [primary key, not null, increment]
  username varchar(35) [not null, unique]
  email varchar(35) [not null, unique]
  password varchar(300) [not null, unique]
  role roles
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table courses {
  id_course integer [primary key, not null, increment]
  course_name varchar(50) [not null]
  points_worth integer(3) [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table user_courses_concluded  {
  user_id integer [ref: > users.id_user, not null]
  course_id integer [primary key, ref: > courses.id_course, not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table activities {
  id_activity integer [primary key, not null, increment]
  course_id integer [primary key, ref: > courses.id_course, not null]
  question varchar(300) [not null, unique]
  option_1 varchar(100) [not null]
  option_2 varchar(100) [not null]
  option_3 varchar(100)
  option_4 varchar(100)
  correct_answer varchar(1) [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table user_score  {
  user_id integer [ref: > users.id_user, not null]
  total_score integer [not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}

Table user_activities_answers {
  user_id integer [ref: > users.id_user, not null]
  activity_id integer [ref: > activities.id_activity, not null]
  created_at timestamp [not null]
  updated_at timestamp [not null]
}
```