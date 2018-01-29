## users
|column name | data type  | details |
| ---------- | ---------- | ------- |
| id         | integer    | null false, primary key |
| username   | string     | null false, indexed     |
| email      | string     | null false, indexed, unique |
| img_url    | string     | null false                  |
| session_token | string  | null false, indexed, unique |
| created_at | datetime   | null false                  |
| updated_at | datetime   | null false                  |


## photos
|column name | data type  | details |
| ---------- | ---------- | ------- |
| id         | integer    | null false, primary key |

## albums
|column name | data type  | details |
| ---------- | ---------- | ------- |
| id         | integer    | null false, primary key |

## comments
|column name | data type  | details |
| ---------- | ---------- | ------- |
| id         | integer    | null false, primary key |

## tags
|column name | data type  | details |
| ---------- | ---------- | ------- |
| id         | integer    | null false, primary key |