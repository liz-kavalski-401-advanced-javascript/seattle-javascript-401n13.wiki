## Event Loop
* it job is to see what runs next
  * reads top to bottom to see what is next.
    * Stack: example is the call-stack were function stack up like a pile of dirty dishes (last in and first out)
* Callback Queue: first in and first out. (like a line)
* In JS in very event driven.
* Promise.all allows to do multiply things at the same time.
  * the data will come back when the longest one to retrieved.
## Callback
* do your work and when it done do mine.
* offload functionality.
* they go and don't come back (don't return)
## Error First Callback
* takes a error and data
* throws the error and stop the system  
## Promises
* do the work and then when it done give me the work and I got it.
* More control
* Promise can resolve and reject.
* the .then() is the resolve
* the .catch() is the reject
* in a list of promises (.then) when it hits an error it will look for closest .catch
## File System
* file system = fs
* Show as a error-frist callback.
* fs.fileread will return the text in a binary  and have to add .toString()
* sometime you will have to nest callback because one callback will need information from the previous callback 
* fs.writeFile  needs a path and content 