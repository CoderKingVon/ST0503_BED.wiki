# Basics of Express.js

Package.json
```bash
// username@ichat.sp.edu.sg p<AdminNo>
{
  "scripts": {
    "init_tables": "node src/configs/createSchema.js && node src/configs/initTables.js",
    "dev": "nodemon index.js",
    "start": "node index.js"
  },
  "dependencies": {
    "dotenv": "^16.5.0",
    "express": "^5.1.0",
    "mysql2": "^3.14.1",
    "nodemon": "^3.1.10"
  },
  "name": "bed-ca1-username",
  "version": "1.0.0",
  "description": "Something about your project",
  "main": "index.js",
  "devDependencies": {},
  "repository": {
    "type": "git",
    "url": "git+https://github.com/ST0503-BED/bed-ca1-username.git"
  },
  "author": "somethingichat.sp.edu.sg <adminNo> <Class>",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/ST0503-BED/bed-ca1-username/issues"
  },
  "homepage": "https://github.com/ST0503-BED/bed-ca1-usernamet#readme",
  "keywords": [
    "nodejs expres mysql2 nodemon dotenv GET PUT POST DELETE Project_Name"
  ]
}
```