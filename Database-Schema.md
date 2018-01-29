## users
|column name    | data type  | details                     |
| ----------    | ---------- | -------                     |
| id            | integer    | null false, primary key     |
| username      | string     | null false, indexed, unique       |
| email         | string     | null false, indexed, unique |
| img_url       | string     | null false                  |
| session_token | string     | null false, indexed, unique |
| password_digest | string | null false    |
| created_at    | datetime   | null false                  |
| updated_at    | datetime   | null false                  |


## photos
|column name | data type  | details                          |
| ---------- | ---------- | -------                          |
| id         | integer    | null false, primary key          |
| user_id    | integer    | null false, indexed, foreign key |
| album_id   | integer    | null false, indexed, foreign key |
| img_url    | string     | null false                       |
| created_at | datetime   | null false                       |
| updated_at | datetime   | null false                       |

## albums
|column name | data type  | details                          |
| ---------- | ---------- | -------                          |
| id         | integer    | null false, primary key          |
| user_id    | integer    | null false, indexed, foreign key |
| cover_photo_id    | integer     | null false                       |
| created_at | datetime   | null false                       |
| updated_at | datetime   | null false                       |

## comments
|column name  | data type  | details                          |
| ----------  | ---------- | -------                          |
| id          | integer    | null false, primary key          |
| user_id     | integer    | null false, indexed, foreign key |
| photo_id    | integer    | null false, indexed, foreign key |
| album_id    | integer    | null false, indexed, foreign key |
| created_at  | datetime   | null false                       |
| updated_at  | datetime   | null false                       |

## tags
|column name | data type  | details                     |
| ---------- | ---------- | -------                     |
| id         | integer    | null false, primary key     |
| created_at | datetime   | null false                  |
| updated_at | datetime   | null false                  |