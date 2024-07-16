Para este projeto, estamos utilizando um banco de dados relacional MySQL + TypeORM para fazer as manipulações, tendo suporte para Typescript.

![image](https://github.com/user-attachments/assets/c723420d-569d-413e-9990-1b21f8e7f75e)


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

Table activities {
  id_activity integer [primary key, not null, increment]
  question varchar(300) [not null, unique]
  option_1 varchar(100) [not null]
  option_2 varchar(100) [not null]
  option_3 varchar(100)
  option_4 varchar(100)
  correct_answer varchar(1) [not null]
  points_worth integer(3) [not null]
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