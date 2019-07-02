## fs module docs
* fs stands for 'file system'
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
* sometime it needs to be looped because it only dose it once.
* Promise can be collected which is stored in an array.
* Flooding: Is a type of network communication that floods the network with a piece of information until all nodes have it.
* It is possible to sand a message to a direct node but a person need to the neighboring nodes to send the message to.
* I'm a little confosed on th async function and how it works?
* Generator are similar to async function.
* Javascript only run one program at a time like a big loop (Event loop).
* Their can be gaps in executions during which other code runs which is bug in async.
## ydkjs - Async
* happens between the now and then part of a program.
* The most common unit of chunk is the function.
* No specification or set of requirements around how the console*.
* Sometime the console.log has issues giving an output. The main reason this may happen is because I/O is a very slow and blocking part of many programs (not just JS).
* parallel is about things being able to occur simultaneously.
* "run-to-completion" behavior is running one program at a time.
* Concurrency is when two or more "processes"(tasks) are executing simultaneously over the same period, regardless of whether their individual constituent operations happen in parallel (at the same instant on separate processors or cores) or not.
* Sometime they interact with each other(which sometime can lead to some issuses) and sometime they don't.
* Cooperative concurrency :the focus isn't so much on interacting via value sharing in scopes.
* Job queue: a queue hanging off the end of every tick in the event loop queue.(what is a queue?) 
## ydkjs - Callbacks
* Plays an important part in Asyn programing.
* Can make the code harder to understand.
* Need to plan carefully and not allow it to do more then one thing at a time.
## ydkjs - Promises
* help with control 
* Help plan and maintain JD=S code better.
## mdn - async/await
* Asynchronous function returns an AsyncFunction object.
* Use promises.
*for snytax https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function.
## understanding jest mocks
* The goal for mocking is to replace something we don’t control with something we do.
* Mocking is a technique to isolate test subjects by replacing dependencies with objects that you can control and inspect.
* different ways to use jest mock https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c