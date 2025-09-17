# Fundamentals of Express.js
***
Here, we will dive into how express.js works using the industry standard of MVC folder structure.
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

### Brief Explanation of some folders:
routes -> To define path and pass the function associated with it from controller folder to the HTTP method
controller -> Handles and passes data (JSON) and calls the function associated with it from model folder for database querying.
model -> Communicate with database (MySQL) using queries/statements.


## ii. CRUD
![CRUD Digram](https://github.com/CoderKingVon/ST0503_BED/blob/main/Images/CRUD.png)

Inside routes folder, the .js file may contain:
```bash
GET Method -> router.get("<url_path>", controlller.Function);
PUT Method -> router.put("<url_path>", controlller.Function);
POST Method -> router.post("<url_path>", controlller.Function);
DELETE Method -> router.delete("<url_path>", controlller.Function);
```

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