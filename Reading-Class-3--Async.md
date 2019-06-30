## fs module docs
* fs stands for 'file system
* Asynchronous form always takes a completion callback as its last argument.
* Synchronous form any exceptions are immediately thrown.
* Why use asynchronous when it prone for errors?
* the rest shows different methods to us with 'fs'
  * https://nodejs.org/dist/latest-v6.x/docs/api/fs.html
## Understanding Error First Callbacks
* callbacks help when handing errors.
* Node depends on asynchronous code to stay fast. 
* The error-first patters help maintain different signatures and styles between each and every module.
* there are two part of the error-first callback
  1.  The first argument of the callback is reserved for an error object. (catch the error)
  2.  The second argument of the callback is reserved for any successful response data.(if no error do this)
*  The error can ignore, handle, or propagated (need some clarification on propagation)   
## Eloquent javascript - Async (Chapter 11)
* Synchronous programming model, things happen one at a time.
* Asynchronous model allows multiple things to happen at the same time.
* Asynchronous use a callback function, which gives a results
* Promise is an asynchronous action that may complete at some point and produce a value.
* a promise can also reject a resolve
## ydkjs - Async

---------------------------------
## ydkjs - Callbacks
## ydkjs - Promises
## mdn - async/await
## understanding jest mocks