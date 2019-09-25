## Code Modules

Model–View–Controller (MVC) is a software architectural pattern commonly used for developing user interfaces which divide the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user. Here are the lists of the application modules:

**app.js**

Sets up a brand new Todo list.

`function Todo(name) {}`

`var todo = new Todo(name);`

@param {string} name: the name of your new to-do list.

**model.js**

Creates a new Model instance and hooks up the storage.

`function Model(storage) {}`

