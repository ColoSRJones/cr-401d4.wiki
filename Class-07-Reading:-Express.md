# Readings: Express

## [using express middleware](https://expressjs.com/en/guide/using-middleware.html)

Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

-Execute any code.
-Make changes to the request and the response objects.
-End the request-response cycle.
-Call the next middleware function in the stack.

## [express middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.html) 

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

## [Video about express middleware](https://www.youtube.com/watch?v=msw1D8oSw5M)

If you’ve used Express, you’ve already written middleware - probably without even knowing it!  In this talk, Robert Damphousse, lead Javascript Developer at Stormpath, will cover the details of what Express Middleware is, how Routers work, and how you can write your own Middleware that can be shared across applications or projects. 

## Routing

## [Routing](https://expressjs.com/en/guide/routing.html)

Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, see Basic routing.

## [supertest](https://github.com/visionmedia/supertest)


## [Express Middleware List](https://expressjs.com/en/resources/middleware.html)


## [HTTP Status Code](https://www.restapitutorial.com/httpstatuscodes.html)