[Database Diagram](https://drawsql.app/vee-alianza/diagrams/mochi)

![image](![image](https://user-images.githubusercontent.com/92604480/166089876-c310283b-1afe-4a7e-9feb-72fc566b9a53.png)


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
| Column Name | Data Type   | Details              |   
|:-----------:|:-----------:|:--------------------:|
| id          | integer     | serial, not null, PK |   
| title       | string(100) | not null             |   
| image       | string(255) | not null             |   
| content     | text        | not null             |   
| userId      | integer     | not null, FK         |   
| about       | text        |                      |  


*FOREIGN KEY ```userId``` REFERENCES ```Users(id)```
## Comments
| Column Name | Data Type   | Details              |   
|:-----------:|:-----------:|:--------------------:|
| id          | integer     | serial, not null, PK |   
| userId      | integer     | not null, FK         |  
| content     | string(255) | not null             |   
| userId      | integer     | not null, FK         | 