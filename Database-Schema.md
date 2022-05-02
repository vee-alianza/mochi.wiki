[Database Diagram](https://drawsql.app/vee-alianza/diagrams/mochi)

![image](https://user-images.githubusercontent.com/92604480/166190529-87c17058-8cc0-473e-b587-cf8c9b1851bf.png)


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

* A ```user``` **.hasMany** ```stories```
* A ```user``` **.hasMany** ```comments```
* A ```user``` **.hasMany** ```commentLikes```
* A ```user``` **.hasMany** ```bookmarks```
* A ```user``` **.hasMany** ```follows```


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

* A ```story``` **.hasMany** ```comments```
* A ```story``` **.hasMany** ```storyLikes```
* A ```story``` **.hasMany** ```bookmarks```
* A ```story``` **.belongsTo** ```user```
* A ```story``` **.belongsTo** ```category```
* FOREIGN KEY ```userId``` REFERENCES ```Users(id)```

## Comments
| Column Name | Data Type   | Details              |   
|:-----------:|:-----------:|:--------------------:|
| id          | integer     | serial, not null, PK |   
| userId      | integer     | not null, FK         |  
| content     | string(255) | not null             |   
| userId      | integer     | not null, FK         | 