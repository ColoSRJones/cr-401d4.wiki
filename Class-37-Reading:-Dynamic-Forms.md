# Reading: Dynamic Forms

## [building forms in react](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)

Redux is a predictable state container for JavaScript apps. Perfect for form with json react. 

It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test. On top of that, it provides a great developer experience, such as live code editing combined with a time traveling debugger.

You can use Redux together with React, or with any other view library. It is tiny (2kB, including dependencies), but has a large ecosystem of addons available.

## [Luke W modern form design](https://channel9.msdn.com/Events/MIX/MIX10/EX03)

## [form design](https://www.youtube.com/watch?v=hPS7LUW7SlA)

## [redux-form](https://redux-form.com/8.2.2/)

Basic Usage Guide
Step 1 of 4: Form reducer
The store should know how to handle actions coming from the form components. To enable this, we need to pass the formReducer to your store. It serves for all of your form components, so you only have to pass it once.

`import { createStore, combineReducers } from 'redux'`
`import { reducer as formReducer } from 'redux-form'`

`const rootReducer = combineReducers({`
  `// ...your other reducers here`
  `// you have to pass formReducer under 'form' key,`
  `// for custom keys look up the docs for 'getFormState'`
  `form: formReducer`
`})`

`const store = createStore(rootReducer)`

Now your store knows how to handle actions coming from the form components.

## [json-schema-form](https://github.com/rjsf-team/react-jsonschema-form)

## [json-schema-form playground](https://rjsf-team.github.io/react-jsonschema-form/)