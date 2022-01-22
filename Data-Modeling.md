Quite often, `relational data model` is the go-to approach when structuring data for an application. This is something tried-and-true for many years. Once mastered, it makes not only development, but the communication in the process, much easier.

We chose Firebase because it's readily available (minimal overhead). While relational data model looks suitable for this application, Firebase is NOT a relational database. We should model data in a way that strikes a balance between having a good relational structure while fit in Firebase.

## Entities

- Schools
- Project Volunteers/Staff (including teachers)
- Students
- Books
- Games
- Punch cards
- ...

## Entities/Tables in a relational model

In a thoroughly normalized relational data model, tables can be created as following (time stamps in each table not enumerated). 

### Schools

| Field Name | Data Type |
|------------|-----------|
| id         | integer   |
| name       | string    |
| city       | string    |
| province   | string    |
| createdAt  | timestamp |
| updatedAt  | timestamp |

### Project Volunteers/Staff

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| name        | string    |
| schoolId    | integer   |
| roles       | string    |
| secondaryId | string    |

### Students

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| name        | string    |
| age         | integer   |
| schoolId    | integer   |
| secondaryId | string    |

### Books

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| title       | string    |
| isbn        | integer   |
| coverUrl    | string    |

### Games

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| hostedBy    | integer   |
| enteredBy   | integer   |
| bookId      | integer   |

#### _Pivot table: Games & Participants (Students)_

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| gameId      | integer   |
| studentId   | integer   |

### Punch Cards

TBD

## Entities in a No-SQL database like Firebase

TBD

