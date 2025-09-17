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
  username VARCHAR(20) NOT NULL,
  email VARCHAR(50) NOT NULL,
  password VARCHAR(255) NOT NULL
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
### E.g. Create

For instance, you want to create a new user. But first, we expect a body that comes with the request:

* Request Body
E.g. 
```bash
{
  username: "Kitty",
  email: "kitty@gmail.com",
  password: "password123"
}
```
Example Code:

* 1. src/routes/userRoutes.js
Hee, it handles the path for the respective method (i.e. POST) and refer it to a controller function (i.e userController.createNewUser)
```bash
const express = require(`express`);
const router = express.Router();

const userController = require('../controllers/userController.js');

router.post("/", userController.createNewUser);

module.exports = router;
```

* 2. src/controllers/userController.js
Here, it validates and handles input, also calls the model function to query the database.
```bash
module.exports.createNewUser = (req, res, next) => {

    // Get from the body data
    const data = req.body;

    if (data.username == undefined || data.email == undefined 
        || data.password == undefined) {

            res.status(400).json({
                Message: "Error username/email/password is undefined!"
            });
        return;
    }

    const callback = (error, results, fields) => {
        if (error) {
            console.error("Error: createNewUser ", error);
            res.status(500).json(error);
        } else {
            // Prints out the query as if you run the SQL statement in the workbench in JSON
            res.status(201).json(results);
        }
    }

    model.insertSingle(data, callback);
}
```

* 3. src/model/userModel.js

Here, it uses a SQL statement to query from the database.
```bash
module.exports.insertSingle = (data, callback) => {

    const SQLSTATEMENT = `INSERT INTO User (username, email, password)
    VALUES (?,?,?);`

    const VALUES = [data.username, data.email, data.password];

    pool.query(SQLSTATEMENT, VALUES, callback);
}
```

***
# NOTE
***
For the other operations such as READ, DELETE and PUT, adjust the code accordingly.

Note that DELETE -> DELETE, PUT -> UPDATE, POST -> INSERT return a result that is not so useful to the user, we have to use middlwares, if you want it to return something else.

E.g. 
```bash
{
  fieldCount: 0,
  affectedRows: 1,
  insertId: 42,
  serverStatus: 2,
  warningCount: 0,
  message: '',
  protocol41: true,
  changedRows: 0
}
```