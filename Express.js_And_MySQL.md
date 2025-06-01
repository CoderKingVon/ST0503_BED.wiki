# Express.js Notes
***

## i. CRUD
![CRUD Digram](https://github.com/CoderKingVon/ST0503_BED/blob/main/Images/CRUD.png)

## ii. Doing CRUD
***
Here, this is where your own code will be inserted. For better understanding, we have made an example below.
Given an initTables.js file with the follow data:

* For src/configs/initTables.js
```bash
CREATE TABLE User
  id INT PRIMARY_KEY INCREMENT,
  age INT NOT NULL,
  username VARCHAR(20) NOT NULL,
  location VARCHAR(100) NOT NULL
```

All the operations follow this process:
```bash
User use a HTTP Method 
-> Express Router to match path and refer it to a Controller function 
-> Controller (Code Logic) and refer it to a Model function
-> Model (Query SQL for data) using statements
```

Example:
```bash
GET /users/:id -> 
router.get("/users/:id", controller.getUserById); -> 

// Controller
module.exports.getUserById = (req, res, next) => {
  ...
  model.getSingle(data, callback);
}

// Model
-> module.exports.getSingle(data, callback) => {
  ...
  const SQLSTATEMENT = `SELECT * FROM User WHERE id = ?;`;
  pool.query(SQLSTATeMENT, values, callback);
}
```
### 1. Create
The process is as follows:
```bash

```
For instance, you want to create a user.