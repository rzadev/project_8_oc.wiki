## Code Modules

Model–View–Controller (MVC) is a software architectural pattern commonly used for developing user interfaces which divide the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user. Here are the lists of the application modules:

## app.js

Sets up a brand new Todo list.

@param {string} name: the name of your new to-do list.

`function Todo(name) {}`

`var todo = new Todo(name);`


## model.js

Creates a new Model instance and hooks up the storage.

@param {object} storage: a reference to the client side storage class

`function Model(storage) {}`

Creates a new to-do model

@param {string} [title]: the title of the task

@param {function} [callback]: the callback to fire after the model is created

`Model.prototype.create = function (title, callback) {}`

Finds and returns a model in storage. If no query is given it'll simply return everything. If you pass in a string or number it'll look that up as the ID of the model to find. Lastly, you can pass it an object to match against.

@param {string|number|object} [query]: a query to match models against

@param {function} [callback]: the callback to fire after the model is found

`Model.prototype.read = function (query, callback) {}`

Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.
	
@param {number} id: the id of the model to update

@param {object} data: the properties to update and their new value

@param {function} callback: the callback to fire when the update is complete.

`Model.prototype.update = function (id, data, callback) {}`

Removes a model from storage

@param {number} id: the ID of the model to remove

@param {function} callback: the callback to fire when the removal is complete.

`Model.prototype.remove = function (id, callback) {}`

WARNING: Will remove ALL data from storage.

@param {function} callback: the callback to fire when the storage is wiped.

`Model.prototype.removeAll = function (callback) {}`

Returns a count of all todos

`Model.prototype.getCount = function (callback) {}`

## view.js

View that abstracts away the browser's DOM completely.

`function View(template) {}`

It has two simple entry points:

`bind(eventName, handler)`

Takes a todo application event and registers the handler

`render(command, parameterObject)`

Renders the given command with the options


## controller.js
Takes a model and view and acts as the controller between them.

@param {object} model: the model instance.

@param {object} view: the view instance.

`function Controller(model, view) {}`














