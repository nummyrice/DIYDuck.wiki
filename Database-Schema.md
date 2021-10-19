to be created
***
**USERS**

| Users       | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| Name        | string(50)    | not null   |
| email       | string(255)    | not null, unique   |
| hashed password    | string    | not null|
| biography   | text      |            |
| profile photo | string |            |
| profession  | string    | |

- questionId references question table
- answerId references answer table

**QUESTIONS**

| Questions   | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| title       | string    | not null
| content     | text(2000)      | not null   |
| userId      | integer| not null FK  |
| categoryID  | integer| not null FK

- userId references users table
- questionId references answers table

**ANSWERS**

| Answers     | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| answer      | text(2000)      | not null   |
| questionId  | integer   | not null FK  |
| userId      | integer   | not null FK   |

- userId references users table
- questionId references question table

**CATEGORY**
| Category    | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| name    | string    | not null   |
| questionId  | integer   | not null FK  |

- questionId references question table


**COMMENTS**
| Comments    | Data Type | Details    |
|-------------|-----------|------------|
| ID          | integer   | PK Not Null|
| comment     | text(1500)      | not null   |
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