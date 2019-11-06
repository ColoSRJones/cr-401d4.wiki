# Combined Reducers, Drag and Drop

## [Combine Reducers](https://redux.js.org/api/combinereducers)

As your app grows more complex, you'll want to split your reducing function into separate functions, each managing independent parts of the state.

The combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to createStore.

The resulting reducer calls every child reducer, and gathers their results into a single state object. The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers()

## [React Beautiful Drag & Drop](https://github.com/atlassian/react-beautiful-dnd)

## [HTML API Drag & Drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)