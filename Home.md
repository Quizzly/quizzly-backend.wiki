## Quizzly Quickstart

`git clone <repo_url>`

`sudo npm -g install sails`

`npm i`

`sails lift`

`localhost:4000`

## Example Routes

These are all `POST` requests

`/:model/find` find array of objects

`/:model/find/:id` find specific object (`findOne()`)

`/:model/create` (needs JSON object in body) create a single object

`/:model/update/:id` (needs JSON object in body) update specific object

`/:model/destroy/:id` destroy specific object

## Technologies Used

[SailsJS (JS version of Ruby on Rails)](http://sailsjs.org/)

[Bluebird Promise Library](http://bluebirdjs.com/docs/getting-started.html)

[Postman](https://www.getpostman.com/)

## SailsJS Docs

[SailsJS: Anatomy](http://sailsjs.org/documentation/anatomy/my-app)

[SailsJS: Associations](http://sailsjs.org/documentation/concepts/models-and-orm/associations)

[SailsJS: Model Attributes](http://sailsjs.org/documentation/concepts/models-and-orm/attributes)

[SailsJS: More Info on Models](http://sailsjs.org/documentation/concepts/models-and-orm/models)

[SailsJS: Creating Routes](http://sailsjs.org/documentation/concepts/controllers/routing-to-controllers)