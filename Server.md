# Express Server
I am using Express to code the server which means I am using NodeJs to run Express.

### ESM
You may have noticed in the package json that I am using esm. So what is esm? It is a ECMAScript module loader.

NodeJs gives you the require function. That function's job is to load modules and make them available to use. So with the require syntax you would bring in express and use it like this:

*const express = require('express');*</br>
*app = express();*

Above, after installing express with *npm i express*, you use it in the server file by first importing it at the top of the page. That is the require syntax and you can see, you create the variable *express* and tell Node to get the module and assign it to the variable. Then on the next line you set the module to run when *app* is used. So later I can say *app.get()* and I am using a *get* method from express.

This is fine and still works well, but with es2015 came *import* which react uses heavily. So it would be really it would be really nice to use the same syntax for the server as well. Node has not got around to fixing this problem yet. They do have a patch that allows you to use the import syntax. Research on the internet gives all sorts of ways and could include configuring babel. According to the Node js docs, __files that end with *.mjs* will be treated as es-6 and can use *import* instead of *require*. Also any file ending in *.js* where the nearest package.json has the *"type"* field with the value of *"module"*.__

That link is here: [Node-docs]('https://nodejs.org/docs/latest-v15.x/api/packages.html')

In other words, add this to your package.json:</br>
"type": "module",   
You can put it under "main": "server.js" and before "scripts": {}  

The one thing to keep in mind when doing this is that every __file__ you import has to have the *.js* put on the end. You create a file with functions, maybe middleware, whatever, when you bring it in and:  

import myFunction from 'myFunctionFile.js';  

You will get a error if it does not have that file extension on the end.

With esm I don't have to remember the *.js* extension. I used esm in the package.json script file to review my code on start. No bringing it into the server file, no config, no forgetting a file extension, no babel. It just works, and I am good with that.

### Database
There are a few ways to handle connecting the database. One way is to import mongoose into server.js and use the connect function supplied by mongoose. This function will take two arguments. The first argument is the uri or connection string, the second argument is a config object to configure MongoDb. It would look like this:
```
mongoose.connect(process.env.MONGO_URI, {
    useUnifiedTopology: true,
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false
});
```
I preferred to abstract this logic out of the server file and put it in a it's own file. Created a folder called config and a file called db and set in the function above and a few console logs to let me know if we connected or if there was a error. Here is the code for the db.js file
```
const connectDb = async () => {
  try {
    const conn = await mongoose.connect(process.env.MONGO_URI, {
      useUnifiedTopology: true,
      useNewUrlParser: true,
      useCreateIndex: true,
      useFindAndModify: false
    });

    console.log(`MongoDb connected: ${conn.connection.host}`);
  } catch (err) {
    console.error(`connect error: ${err.message}`);
    process.exit(1);
  }
};
```
Notice that I use async / await. Decided on try catch block for some error control. What does process.exit(1) mean? [docs]('https://stackoverflow.com/questions/43147330/what-is-difference-between-method-process-exit1-and-process-exit0-in-node-js'), but 1 means that you exit with an uncaught exception.

Now I can import the connectDb function and and call it in the server file.
