### The difference between componentWillReceiveProps and componentWillUpdate?

componentWillReceiveProps is called before componentWillUpdate in React's update lifecycle. componentWillReceiveProps allows to call setState. On the other hand componentWillUpdate is a callback to use when you need to response to a state change.

The fundamental difference between props and state is that state is private to the component. That's why parent component or anybody else cannot manipulate the state (e.g. call setState) of the component. So the default workflow for the parent-child components relationship would be the following:

- Parent passes new props to the child
- Child handles new props in 'componentWillReceiveProps', calls setState if necessary
- Child handles new state in 'componentWillUpdate', but if your component is stateful, handling props in 'componentWillReceiveProps' will be enough.
