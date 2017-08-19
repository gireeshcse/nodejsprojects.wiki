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
One way to overcome the above limitation is to use **Redis** as a session store.
<p>Redis is an open source (BSD licensed), in-memory data structure store, used as a database, cache and message broker. It supports data structures such as strings, hashes, lists, sets, sorted sets with range queries, bitmaps, hyperloglogs and geospatial indexes with radius queries. </p>
**Redis is an in-memory key-value store**.To use a Redis store, we need run redis locally and **connect-redis** Requires redis >= 2.0.0 for the SETEX command.

    var RedisStore = require('connect-redis')(session);
    app.use(session({
    secret: 'secret',
    saveUninitialized: true,
    resave: true,
    store: new RedisStore(
    {url: 'redis://localhost:6379'})
    })
    );

<p>Handling lost connections to redis. Create a following middleware. </p>

    app.use(function (req, res, next) {
      if (!req.session) {
        return next(new Error('oh no')) // handle error 
      }
      next() // otherwise continue 
    })
<p>**Note:**our session is tracked with a cookie, but unfortunately, this is a signed value. We
can get access to this by changing our cookieParser middleware to use the same
secret as the session middleware.Remember that the secret passed must match the one used for the session.
This is because the session middleware creates the cookie and the cookieParser
middleware reads it out. We will now have req.signedCookies. </p>

    app.use(cookieParser('secret'));

connect.sid will be in  **req.signedCookies**. connect-redis will prepend sess: to all the session keys
in Redis. To see our session, we will run GET sess:YOUR-SESSION-ID in redis-cli.Then will get session data of that particular session.





