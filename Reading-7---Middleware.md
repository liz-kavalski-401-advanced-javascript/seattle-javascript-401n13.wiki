##Using Express Middleware
* Middleware are functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle
* Express is a routing and middleware web framework 
* Middleware allows to the fellowing tasks: execute any code, make changes to the request and the response objects,end the request-response cycle, and call the next middleware function in the stack.
* What would happen if it left hanging? (if the middleware function does not end the request-response cycle)
* **Application-level middleware** to an instance of the app object by using the app.use() and app.METHOD() functions, where METHOD is the HTTP method of the request that the middleware function handles (such as GET, PUT, or POST) in lowercase.
* **Router-level middleware** works in the same way as application-level middleware, except it is bound to an instance of express.Router().
  * what dose the express.Router do?
* Define *error-handling middleware* functions in the same way as other middleware functions, except with four arguments instead of three, specifically with the signature (err, req, res, next)):
  * Require four argument to work
##Express Middleware
* These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.
* Order of the middleware is important 
* Why would anyone use the third-party middle-ware. 
