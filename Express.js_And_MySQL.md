# Express.js Notes
***


## i. Folder Structure
Mainly focus on the `src/` subfolders and index.js at root.

```bash
project-root/
├── .github/
├── node_modules/
├── src/
│   ├── configs/
|       ├── createSchema.js
|       ├── initTables.js
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── app.js
│   └── tests/
├── .env
├── .gitignore
├── index.js
├── package-lock.json
├── package.json
└── readme.md
```

## ii. CRUD
![CRUD Digram](https://github.com/CoderKingVon/ST0503_BED/blob/main/Images/CRUD.png)

## iii. Template
***

Here, it describes the template required to make a working express.js with MySQL database. Required before making your own code.

### 1. Required Packages:

Run the command in the VSCode command prompt to make the express server work, together with nodemon, dotenv and mysql2.

```bash
npm i mysql2 nodemon dotenv express
```

### 2. .env
Located at the root folder.
```bash
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=password
DB_DATABASE=pokemon
```

### 3. src/services/db.js

```bash
require('dotenv').config(); //read .env file and set environment variables

const mysql = require('mysql2');

const setting = {
    connectionLimit : 10, //set limit to 10 connection
    host     : process.env.DB_HOST, //get host from environment variable (.env file)
    user     : process.env.DB_USER,
    password : process.env.DB_PASSWORD,
    database : process.env.DB_DATABASE,
    multipleStatements: true, //allow multiple sql statements
    dateStrings: true //return date as string instead of Date object
}

const pool = mysql.createPool(setting);

module.exports = pool; //Exported to be used for Model files
```

### 4. src/configs/createSchema.js

```bash
// ##############################################################
// REQUIRE MODULES
// ##############################################################
const pool = require("../services/db");

// ##############################################################
// GET DATABASE NAME FROM POOL CONFIG
// ##############################################################
const database = pool.config.connectionConfig.database;

// ##############################################################
// SET DATABASE NAME TO NULL IN POOL CONFIG
// 
// This is necessary because the database must be created
// ##############################################################
pool.config.connectionConfig.database = null; // set database to null to create the database

// ##############################################################
// DEFINE SQL STATEMENTS
// ##############################################################
const CHECK_DB_SQL = `SELECT SCHEMA_NAME FROM INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME = '${database}'`;
const CREATE_DB_SQL = `CREATE DATABASE IF NOT EXISTS ${database}`;

// ##############################################################
// RUN SQL STATEMENTS
//
// Check if database exists
// ##############################################################
pool.query(CHECK_DB_SQL, (error, results) => {
  if (error) {
    console.error('Error checking database:', error);
    connection.release();
    return;
  }
  console.log('results:', results);
  if (results.length === 0) {
    // If database does not exist, create it
    console.log(`Database "${database}" does not exists`);
    // Execute the SQL query to create the database
    pool.query(CREATE_DB_SQL, (error, results) => {
      if (error) {
        console.error("Error creating database:", error);
      } else {
        console.log(`Database "${database}" has been created successfully`);
      }
      process.exit();
    });
  }
  else {
    // Database already exists
    console.log(`Database "${database}" already exists`);
    process.exit();
  }
});
```

### 5. src/app.js
Used to define the ports and host that the server will run on.

```bash
//////////////////////////////////////////////////////
// INCLUDES
//////////////////////////////////////////////////////
const mainRoutes = require("./routes/mainRoutes.js");
const express = require(`express`);

//////////////////////////////////////////////////////
// CREATE APP
//////////////////////////////////////////////////////
const app = express();


//////////////////////////////////////////////////////
// USES
//////////////////////////////////////////////////////

// VERY IMPORTANT
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

//////////////////////////////////////////////////////
// SETUP ROUTES
//////////////////////////////////////////////////////
app.use("/", mainRoutes);
app.get("/", (req, res) => {
    res.send("I am alive!");
});

//////////////////////////////////////////////////////
// EXPORT APP
//////////////////////////////////////////////////////
module.exports = app;
```

## iv. Doing CRUD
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

All the operatins follow this process:
```bash
User use a HTTP Method -> Express Router to match path and refer it to a Controller -> Controller (Code Logic) -> Model (Query SQL for data)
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