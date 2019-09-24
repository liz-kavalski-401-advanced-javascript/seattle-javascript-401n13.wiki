### Context
link to the actually reading [click here](https://reactjs.org/docs/context.html)
* Context provides a way to pass data through the component tree without having to pass props down manually at every level.
* Context is designed to share data that can be considered “global” for a tree of React components.
  *  Current authenticated user
  * theme, 
  *  preferred language
*  Context is primarily used when some data needs to be accessible by many components at different nesting levels.
*  React.createContext= Creates a Context object.
*  Context.Provider= Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.
   *  Accepts a value prop to be passed to consuming components that are descendants of this Provider.
* The propagation from Provider to its descendant consumers is not subject to the shouldComponentUpdate method, so the consumer is updated even when an ancestor component bails out of the update.
*  The contextType property on a class can be assigned a Context object created by React.createContext().
*  Context.Consumer=A React component that subscribes to context changes. This lets you subscribe to a context within a function component.Requires a function as a child.
