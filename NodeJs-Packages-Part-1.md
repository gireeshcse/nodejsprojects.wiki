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
<p>Sample Code for using middleware</p>

    //Express comes with its own logging middleware, which is express.logger().
    var log = require('./middleware/log');
    app.use(log.logger);

./middleware/log.js

    exports.logger = function logger(req, res, next){
    //we can write this log to the file or database
    console.log(req.url);
    next();
    };

In app.js

    //To serve static files such as css js etc place them in folder use following statement
    app.use(express.static(__dirname + '/static'));

The express session uses cookies, so the cookie object needs to be present before it can use the session.
The session middleware adds a new object to our request, which is req.session.

    var cookieParser = require('cookie-parser');
    app.use(cookieParser());
    var session = require('express-session');
    //secret and resave options required 
    app.use(session({secret:'samplekey', saveUninitialized: true, resave: true}));

<p>The secret option uses the string we pass in to create a hash of our session ID,so we can tell if someone has tried to tamper with our cookie (also known as a request forgery)</p>
<p>we can use http://randomkeygen.com/ or http://www.guidgenerator.com/ to get a unique secure secret</p>
<p>The cookie parser gives us access to req.cookies.To create a cookie in javascript</p>

    document.cookie="test=Test Cookie"

<p>To set cookie at server side</p>

    res.cookie('IndexCookie', 'This was set from Index');

<p>To get rid of cookie</p>

    res.clearCookie('IndexCookie');

<p>Sessions allow us to store data about requests that are tied together with a cookie.
HTTP is stateless, but cookies that map back to a session allow us to know that this
is the same browser making multiple requests.</p>
<p>A simple page counter using session</p>

    app.use(function(req, res, next){
    if(req.session.pageCount)
    req.session.pageCount++;
    else
    req.session.pageCount = 1;
    next();
    });

**One limitation to how we have set session till now is that only the node instance that created**
**the session also has access to it. If we run multiple node instances, you will need to**
**have a different session store from memory.**

