## Code Modules

Model–View–Controller (MVC) is a software architectural pattern commonly used for developing user interfaces which divide the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user. Here are the lists of the application modules:

**app.js**

Sets up a brand new Todo list.

@param {string} name: the name of your new to-do list.

`function Todo(name) {}`

`var todo = new Todo(name);`


**model.js**

Creates a new Model instance and hooks up the storage.

@param {object} storage: a reference to the client side storage class

`function Model(storage) {}`

Creates a new to-do model

@param {string} [title] The title of the task

@param {function} [callback] The callback to fire after the model is created

`Model.prototype.create = function (title, callback) {}`

Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against

@param {string|number|object} [query] A query to match models against

@param {function} [callback] The callback to fire after the model is found

`Model.prototype.read = function (query, callback) {}`


