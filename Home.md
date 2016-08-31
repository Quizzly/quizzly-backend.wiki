## Quizzly Quickstart

`git clone <repo_url>`

`sudo npm -g install sails`

`npm i`

`sails lift`

`localhost:4000`

## Example Routes

These are all `POST` requests

`/:model/find` find array of objects

`/:model/find/:id` find specific object (same as `findOne()` object in backend)

`/:model/create` create a single object (needs JSON object in body)

`/:model/update/:id` update specific object (needs JSON object in body)

`/:model/destroy/:id` destroy specific object

**All of these calls use the jQuery networking libraries**

```javascript
var professor = {
  email: 'miller@usc.edu',
  firstName: 'Jeffrey',
  lastName: 'Miller',
  etc...
};

$.post('http://localhost:1337/professor/create', professor)
.then((newProfessor) => {
  console.log("A new professor!", newProfessor);
});
```

However, there is an API wrapper located at `/src/modules/Api.js` that allows us to write this more cleanly
```javascript
Api.db.create('professor', professor)
.then((newProfessor) => {
  console.log("A new professor!", newProfessor);
});
```

## Database Setup

Quizzly uses MongoDB

[MongoDB Docs](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)

`$ brew update` install homebrew here http://brew.sh/

`$ brew install mongodb` this takes awhile

**go to `quizzly-backend` folder**

`$ mkdir mongo`

`$ mkdir mongo/db1`

`$ mongod --dbpath mongo/db1` while in the `quizzly-backend` directory

**open a new terminal tab and go to corner_backend**

`$ npm i sails-mongo`

**add these files**

`config/connections.js`

```javascript
module.exports.connections = {
  someMongodbServer: {
    adapter: 'sails-mongo',
    host: 'localhost',
    port: 27017,
    // user: 'username',
    // password: 'password',
    // database: 'your_mongo_db_name_here'
  },
};
```

`config/models.js`

```javascript
module.exports.models = {
  connection: 'someMongodbServer',
  migrate: 'alter'
};
```

`$ sails lift`

**open a new terminal tab and go to corner_backend**

`$ mongo` you are now in the mongo terminal

`> db` shows current database

`> use sails` uses the sails db

`> show tables` shows the sails tables

`> db["3test"].find().pretty()` finds all users in the db

--------------------------------------
**migrate db to make a backup**

`$ sudo mkdir /var/backups/mongobackups`

``$ sudo mongodump --db newdb --out /var/backups/mongobackups/`date +"%m-%d-%y"```

## Technologies Used

[SailsJS (JS version of Ruby on Rails)](http://sailsjs.org/)

[Bluebird Promise Library](http://bluebirdjs.com/docs/getting-started.html)

[Postman](https://www.getpostman.com/)

[Robomongo](https://robomongo.org/download)

## SailsJS Docs

[SailsJS: Anatomy](http://sailsjs.org/documentation/anatomy/my-app)

[SailsJS: Associations](http://sailsjs.org/documentation/concepts/models-and-orm/associations)

[SailsJS: Model Attributes](http://sailsjs.org/documentation/concepts/models-and-orm/attributes)

[SailsJS: More Info on Models](http://sailsjs.org/documentation/concepts/models-and-orm/models)

[SailsJS: Creating Routes](http://sailsjs.org/documentation/concepts/controllers/routing-to-controllers)