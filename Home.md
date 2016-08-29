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