Quite often, `relational data model` is the go-to approach when structuring data for an application. This is something tried-and-true for many years. Once mastered, it makes not only development, but the communication in the process, much easier.

We chose Firebase because it's readily available (minimal overhead). While relational data model looks suitable for this application, Firebase is NOT a relational database. We should model data in a way that strikes a balance between having a good relational structure while fit in Firebase.

## Entities

- Schools
- Project Volunteers/Staff (including teachers)
- Students
- Books
- Reading Activities
- Punch cards
- ...

## Entities/Tables in a relational model

In a thoroughly normalized relational data model, tables can be created as following (time stamps in each table not enumerated). 

### Schools

| Field Name | Data Type |
|------------|-----------|
| id         | integer   |
| name       | string    |
| Village/村 | string   |
| town/乡镇  | string    |
| city/市县  | string   |
| County/地区| string    |
| province   | string    |
| createdAt  | timestamp |
| updatedAt  | timestamp |

### Project Volunteers/Staff/Teachers
HH?? 教师相关数据包括：今年教的年级，目前阅读级别，在多个项目里的职责，每个职责会有不同的相关数据等等。
在目前这个最简单的学生晋级体系里，教师的第一职责是学生在校英语教师，其相关数据包括学校、今年的年级。
然后这些教师也会作为活动老师来带学生做游戏、做阅读讨论等等。

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| name        | string    |
| schoolId    | integer   |
| previousSchId | integer |
| roles       | string    |
| secondaryId | string    |

### Students
HH 萤火虫体系是跟着教师转而不是学校运作，teacherID 指向带这个学生进入萤火虫的学校教师。
但是学生可能会换老师，常有这个老师不再 current 的情况。
学生在萤火虫的级别可能有两大类，一个是在学生群里的观望入门青铜白银黄金，一个是加入RTL后的预备书童秀才举人等，这种情况是 string 更容易扩张吧？

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| name        | string    |
| age         | integer   |
| schoolGradeinYear | integer |
| fireFlyLevel | string  |
| teacherId   | integer   |
| isTeacherCurrent | Boolean|
| secondaryId | string    |

### Books

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| title       | string    |
| Author      | string    |
| isbn        | integer   |
| coverUrl    | string    |
| bookSeries  | string    |
| Publisher   | string    |
| Publish Year | integer  |
| FireFly Level | string  |
| Lexile      | integer   |
| Award       | string    |

### Reading Activities
HH there can be up to 3 books per reading game. 
Do we want to have multiple bookID field?

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| hostedBy    | integer   |
| enteredBy   | integer   |
| bookId      | integer   |
| type        | string    |

_type_: `reciting` or `game`

#### _Pivot table: Reading Activity & Participants (Students)_

(Many-to-many relationship between reading activities and students)

| Field Name  | Data Type |
|-------------|-----------|
| id          | integer   |
| activityId  | integer   |
| studentId   | integer   |

### Punch Cards

TBD

## Entities in a No-SQL database like Firebase

### Schools

```
{
    "schools": {
        "1": {
            "name": "school name",
            "city": "school city",
            "province": "school province"
        },
        "2": {
            "name": "school name",
            ....
        }
    }
}
```

### People

```
{
    "People": {
        "1": {
            "name": "teacher/volunteer name",
            "school": "uniquely identifiable school name",
            "birthYear": "optional year of birth, may help with identification",
            "roles": [
                "role 1, e.g. teacher, volunteer, etc.",
                "role 2"
            ],
            "secondaryId": "in case there are people with same name in the same school"
        },
        "2": {
            "name": "student name",
            "school": "uniquely identifiable school name",
            "birthYear": "year of birth, may help with identification",
            "roles": [
                "student"
            ],
            "secondaryId": "in case there are people with same name in the same school"
            ....
        }
    }
}
```

### Books

```
{
    "books": {
        "1": {
            "title": "book title",
            "isbn": "ISBN",
            "coverUrl": "optional image URL"
        },
        "2": {
            "title": "book title",
            ....
        }
    }
}
```

### Reading Activities

```
{
    "readingActivities": {
        "1": {
            "hostedBy": "unique identifiable name of a teacher/volunteer",
            "enteredBy": "unique identifiable name of a teacher/volunteer",
            "book": "unique identifiable name or title of a book",
            "type": "exact string: either 'game' or 'reciting'",
            "participants": [
                "uniquely identifiable student name",
                "uniquely identifiable student name",
                ...            
            ]
        },
        "2": {
            "hostedBy": "unique identifiable name of a teacher/volunteer",
            ....
        }
    }
}
```

### Punch Cards

TBD 

---

**WORK IN PROGRESS**