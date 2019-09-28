## Code Modules

Model–View–Controller (MVC) is a software architectural pattern commonly used for developing user interfaces which divide the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user. Here are the lists of the application modules:

## app.js

Sets up a brand new Todo list.

Constructor parameter:

* {string} name: the name of your new to-do list.

![app.js](https://cdn1.imggmi.com/uploads/2019/9/27/fd89909a9a86314a9a59ddf90d224b9f-full.jpg)


## model.js

Creates a new Model instance and hooks up the storage.

Constructor parameter:

* {object} storage: a reference to the client-side storage class

![model.js](https://cdn1.imggmi.com/uploads/2019/9/27/794c5a35e0717f166752bfff9eb8382e-full.jpg)


## view.js

View that abstracts away the browser's DOM completely.

![view.js](https://cdn1.imggmi.com/uploads/2019/9/27/241e61fda1f77ae1d98642859507d7f9-full.jpg)

## controller.js

Takes a model and view and acts as the controller between them.

Constructor parameters:

* {object} model: the model instance.

* {object} view: the view instance.

![controller.js](https://cdn1.imggmi.com/uploads/2019/9/27/793acf8f0757242045653b7c4d42b6d6-full.jpg)


## store.js

Creates a new client-side storage object and will create an empty collection if no collection already exists.

Constructor parameters:

* {string} name: the name of our DB we want to use

* {function} callback: our fake DB uses callbacks because in real life you probably would be making AJAX calls

![store.js](https://cdn1.imggmi.com/uploads/2019/9/27/d5a0f4bbdf2bf255d638d8c9b3b55cd8-full.jpg)


## template.js

Sets up defaults for all the Template methods such as a default template

![template.js](https://cdn1.imggmi.com/uploads/2019/9/27/caee36cb5c039703b4ea63bc9b2a733a-full.jpg)


## helpers.js

![helpers.js](https://cdn1.imggmi.com/uploads/2019/9/27/26f39f0f8aa55bcc2e2f98bd40a1c816-full.jpg)



