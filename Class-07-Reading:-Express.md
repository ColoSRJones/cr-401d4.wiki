# Readings: Express

## [using express middleware](https://expressjs.com/en/guide/using-middleware.html)

Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

## Middleware functions can perform the following tasks:

-Execute any code.
-Make changes to the request and the response objects.
-End the request-response cycle.
-Call the next middleware function in the stack.

## [express middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.html) 

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

## [Video about express middleware](https://www.youtube.com/watch?v=msw1D8oSw5M)

If you’ve used Express, you’ve already written middleware - probably without even knowing it!  In this talk, Robert Damphousse, lead Javascript Developer at Stormpath, will cover the details of what Express Middleware is, how Routers work, and how you can write your own Middleware that can be shared across applications or projects. 

## [Routing](https://expressjs.com/en/guide/routing.html)

Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, see Basic routing.

## [supertest](https://github.com/visionmedia/supertest)

HTTP assertions made easy via [superagent](http://github.com/visionmedia/superagent).

## About

The motivation with this module is to provide a high-level abstraction for testing
HTTP, while still allowing you to drop down to the [lower-level API](https://visionmedia.github.io/superagent/) provided by superagent.

## Getting Started

Install SuperTest as an npm module and save it to your package.json file as a development dependency:

```bash
npm install supertest --save-dev
```

  Once installed it can now be referenced by simply calling ```require('supertest');```


## [Express Middleware List](https://expressjs.com/en/resources/middleware.html)

Assuming you’ve already installed Node.js, create a directory to hold your application, and make that your working directory.

$ mkdir myapp
$ cd myapp
Use the npm init command to create a package.json file for your application. For more information on how package.json works, see Specifics of npm’s package.json handling.

$ npm init
This command prompts you for a number of things, such as the name and version of your application. For now, you can simply hit RETURN to accept the defaults for most of them, with the following exception:

entry point: (index.js)
Enter app.js, or whatever you want the name of the main file to be. If you want it to be index.js, hit RETURN to accept the suggested default file name.

Now install Express in the myapp directory and save it in the dependencies list. For example:

$ npm install express --save
To install Express temporarily and not add it to the dependencies list:

$ npm install express --no-save


## [HTTP Status Code](https://www.restapitutorial.com/httpstatuscodes.html)

200 OK - 404 Not Found