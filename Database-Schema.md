to be created
***
| User        | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| Name        | string    | not null   |
| email       | string    | not null   |
| password    | string    | not null   |
| biography   | text      |            |

| Questions   | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| Question    | text      | not null   |
| answerId    | integer   | not null FK  |
| userId      | integer| not null   |

| Answers     | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| answer      | text      | not null   |
| questionID  | integer   | not null FK  |
| userId      | integer   | not null FK   |