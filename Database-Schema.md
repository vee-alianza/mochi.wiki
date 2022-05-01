[Database Diagram](https://drawsql.app/vee-alianza/diagrams/mochi)

![image](https://user-images.githubusercontent.com/92604480/166137649-5d48c504-3f2f-44eb-b93c-d741a4d6e9a0.png)


## Users
| Column Name    | Data Type     | Details              |   
|:--------------:|:-------------:|:--------------------:|
| id             | integer       | serial, not null, PK |   
| fullName       | string(50)    | not null             |  
| userName       | string(50)    | not null             |  
| email          | string(50)    | not null, unique     |   
| hashedPassword | string.binary | not null             |   
| about          | text          |                      |   
| profileImage   | string(255)   | not null             |   

* A ```User``` **.hasMany** ```stories```

## Stories
| Column name  | Data Type | Details              |
|:------------:|:---------:|:--------------------:|
| id           | integer   | serial, not null, PK |
| title        | string    | not null             |
| recipe       | text      | not null             |
| ingredients  | text      | not null             |
| instructions | text      | not null             |
| timeframe    | string    | not null             |
| image        | string    | not null             |
| userId       | integer   | not null, FK         |

* A ```Story```
* FOREIGN KEY ```userId``` REFERENCES ```Users(id)```

## Comments
| Column Name | Data Type   | Details              |   
|:-----------:|:-----------:|:--------------------:|
| id          | integer     | serial, not null, PK |   
| userId      | integer     | not null, FK         |  
| content     | string(255) | not null             |   
| userId      | integer     | not null, FK         | 