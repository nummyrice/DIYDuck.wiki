to be created
***
**USERS**

| Users       | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| Name        | string    | not null   |
| email       | string    | not null, unique   |
| password    | string    | not null, hashed|
| biography   | text      |            |
| profile photo | image   |            |
| profession  | string    | not null   |

**QUESTIONS**

| Questions   | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| Question    | text      | not null   |
| answerId    | integer   | not null FK  |
| userId      | integer| not null FK  |
| categoryID  | integer| not null FK

- userId references users table
- answerId references answers table

**ANSWERS**

| Answers     | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| answer      | text      | not null   |
| questionId  | integer   | not null FK  |
| userId      | integer   | not null FK   |

- userId references users table
- questionId references question table

**CATEGORY**
| Category    | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| category    | string    | not null   |
| questionId  | integer   | not null FK  |

- questionId references question table


**COMMENTS**
| Comments    | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| comment     | text      | not null   |
| answerId    | integer   | not null FK  |
| userId      | integer   | not null FK   |

- userId references user table 
- answerId references answers table

**LIKES**
| Likes       | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| answerId    | integer   | not null FK  |
| userId      | integer   | not null FK  |

- userId references user table 
- answerId references answers table