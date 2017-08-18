Using following npm Packages 
* body-parser
* connect-flash
* connect-redis
* cookie-parser
* csurf
* ejs
* express
* express-partials
* express-session
* redis

**express**<br>
Express is a minimal and flexible Node.js web application framework that provides a robust set of features for web and mobile applications. 

`var express = require('express');`<br>
`var app = express();`
<br>
**Middleware** functions are functions that have access to the request object (req), the response object (res), and the next function in the application’s request-response cycle. The next function is a function in the Express router which, when invoked, executes the middleware succeeding the current middleware.
<br>
Middleware functions can perform the following tasks:
* Execute any code.
* Make changes to the request and the response objects.
* End the request-response cycle.
* Call the next middleware in the stack.
<br>**To load the middleware function, call app.use(), specifying the middleware function**<br>
**The order of middleware loading is important: middleware functions that are loaded first are also executed first.**
**Types of middleware**
* Application-level middleware
* Router-level middleware
* Error-handling middleware
* Built-in middleware
* Third-party middleware<br>
**Methods in express**
express.static()
This is the only built-in middleware function in Express. It serves static files and is based on serve-static.<br>
express.Router([options])<br>
Creates a new router object.<br>
*The app.locals object has properties that are local variables within the application.
<p>Once set, the value of app.locals properties persist throughout the life of the application, in contrast with res.locals properties that are valid only for the lifetime of the request.</p>
