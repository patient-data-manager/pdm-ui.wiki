Below is a list of best practices for this repo. Some of these guidelines are agreed upon best practices from the JS/React/Redux community, others are simply stated rules to keep the codebase clean and consistent. If you feel anything in here should be changed, please feel free to discuss with the team.

## TODO before you make a Pull Request
* Make sure you've followed all guidelines in the rest of this document
* Remove any `console.log` or `console.debug` statements you may have used for debugging
* Run `yarn run lint` and fix any linting errors you have (note: you can also run `yarn run lint --fix` to automatically fix some of the rules like spacing)
* Run `yarn test` and make sure all tests pass including any tests you've added
* Make sure your code is DRY ("Don't Repeat Yourself") - in other words, try not to duplicate code
* Add comments to your code only where you need to explain complex thoughts
* Make sure your branch is rebased with the branch you're merging into

## General
* Use 2 space tabs (eslint rule)
* Use semicolons (eslint rule)
* Do not use single letter variables like `r` (instead use words like `result` to make the code more readable)
* Use `yarn` to handle dependencies, not `npm`
* Make sure all dependencies in `package.json` have a version
* When using quotes for attributes in JSX, use double quotes, otherwise use single quotes (eslint rule)
* When writing javascript objects, if the object is inside JSX, don't include a space between the brackets, otherwise do: 
  ```javascript
  render() {
    const myObject = { id: 1 }; // spaces between brackets

    return <div>{myObject}</div>; // JSX = no spaces between brackets
  }
  ```

## Naming Conventions
* Use lowerCamelCase for all javascript variables and filenames (ex. `providersList`) except for component names, where you should use CamelCase (ex. `MyComponent`)
* Boolean variables, or functions that return a boolean value, should start with “is,” “has” or “should”
* Functions should be named for what they do, not how they do it (ex. `loadConfig`, not `loadConfigFromServer`)
* Use uppercase for constants
* Begin all React render partials with `render` (ex. `renderHeader = () => { ... }`)
* Begin all event handlers with `handle` (ex. `handleClick = () => { ... }`)

## FontAwesome
* In this project we use `FontAwesomeIcons`, which allows us to use to FontAwesome 5 icons:
   ```javascript
      import { FontAwesomeIcon } from '@fortawesome/react-fontawesome';
      ...
      <FontAwesomeIcon icon="check" />
      ...
   ```
* All font awesome icons need to be initialized in `src/utils/fontAwesomeConfig.js`:
   ```javascript
      import { faCheck } from '@fortawesome/free-solid-svg-icons';
      library.add(faCheck);
   ```

## ES6 Javascript
* Use class properties when writing functions, which gets rid of the need to bind the context of our class methods to the class’ context:
  ```javascript
  myFunction = () => { ... } // do this - arrow functions adopt the context they’re defined in

  // not this
  constructor() { this.myFunction.bind(this); }
  myFunction() { ... }

  // nor this
  render() {
    return <div onClick={() => this.myFunction()}></div>;
  }
  ```
* Use small functions, each with a single responsibility (this could mean breaking up complex functions or components into many smaller ones)
* Destructure where it makes sense
  * Ex. Use `import React, { Component } from 'react';` => `class MyComponent extends Component {}`
  * Ex. Define props and state at the start of functions if using more than once: `const { loading, user } = this.props;`
* Don't use ternary operators with a null catch:
  ```javascript
  { booleanTest && <MyComponent /> } // do this
  { booleanTest ? <MyComponent /> : null } // not this
  ```
* When iterating over arrays:
  * Use `.map()` when you need to create a new array with the results of calling a provided function on every element in the calling array (most common)
  * Use `.forEach()` when you need to execute a provided function once for each array element
  * If mapping over data and returning JSX, make sure to include a unique `key` attribute in the parent node
* When building strings, don't use `+`, instead use template literals:
   ```javascript
      const index = 1;
      const myClass = `${index} is the index`;
   ```

## CSS
* Use [SASS](https://sass-lang.com/)
* Nest selectors where you can
* All components should have a class name that matches the component name, so all SASS rules can live under that selector:
  ```scss
  .providers {
    ... // all Providers component rules live here
  }
  ```
* Use variables for all colors, found in `src/styles/elements/variables.scss`;
* Mirror file structure of components and containers
* Styles shared across components live in `src/styles/elements`
* Stay away from Bootstrap if you can (may phase out later) and use [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) instead
* Use [SASS Mixins](https://sass-lang.com/guide) when you need to create groups of CSS declarations to use in multiple places
* When setting font sizes, use `em`, not `px` (ex. `font-size: 1.2em;`)

## React/Redux
* Use containers only when it makes sense for a component to have direct access to the redux store (ex. if it's a route), otherwise it should be a component
* Use stateless functional components if the component is render-only, instead of defining a class:
  ```javascript
  const TableRowWrapper = ({ children }) => (
    <tr>
      {children}
    </tr>
  );
  ```
* Break up your component into new components if any of these apply:
  * Your code’s functionality has become unwieldy (hundreds of lines)
  * A part of your component represents its own thing
  * You plan to reuse a part of your component elsewhere
* Use React [PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html) on every component and container if any props are passed in (remember to `import PropTypes from 'prop-types';`)
* Use `defaultProps` for any component that has any default props, or when a propType is not required (note: containers don't need defaultProps since they come directly from the redux store)
* Components/containers should all follow the following basic structure:
  * Imports - from dependencies
  * Imports - relative paths (break these up by type - ex. actions, utils, components)
  * Constants, if any
  * Class header - use `export default` if not a container or doesn't need a constructed export
    * Constructor, if needed
    * React Lifecycles, if needed
    * Class functions, if needed
    * Class render partials, if needed (ex. `renderHeader = () => { ... }`)
    * Class render function (ex. `render() { return (...); }`)
  * propTypes (ex. `MyComponent.propTypes = { ... };`)
  * defaultTypes, if any (ex. `MyComponent.defaultTypes = { ... };`)
  * mapDispatchToProps, if container with actions:
    ```javascript
    function mapDispatchToProps(dispatch) {
      return bindActionCreators({
        loginUser // actions go here
    }, dispatch);
    ````
  * mapStateToProps, if container with props from state:
    ```javscript
    function mapStateToProps(state) {
      return {
        isAuthenticated: state.auth.isAuthenticated // props derived from redux store
      };
    }
    ```
  * Export statement, if container or requires a constructed export: `export default connect(mapStateToProps, mapDispatchToProps)(MyComponent);`
* Don't use `displayName` unless you want the name to be different from the function or class (it's inferred)
* When returning a React block, the syntax differs if the block you're returning is one line or multiple lines:
   ```javascript
      return <div>Some text<div>;
   ```
   vs.
   ```javascript
      return (
         <div>
            <span>Some text</span>
         </div>
      );
   ```

### Actions
* All API calls should be made from an action
* Handle all success and failures in the action, not the component:
```javascript
import * as types from './types';
import axios from 'axios';

// ------------------------- LOAD PROVIDERS -------------------------------- //

function requestProviders() { // this function allows us to know when the request starts
  return {
    type: types.PROVIDERS_REQUEST
  };
}

function loadProvidersSuccess(providers) { // this function handles successful calls
  return {
    type: types.LOAD_PROVIDERS_SUCCESS,
    providers
  };
}

function loadProvidersFailure(error) { // this function handles unsuccessful calls
  return {
    type: types.LOAD_PROVIDERS_FAILURE,
    status: error.response.status,
    statusText: error.response.statusText
  };
}

function sendProvidersRequest() { // this function makes the API call
  return new Promise((resolve, reject) => {
    axios.get(`/api/v1/providers`)
      .then(result => resolve(result.data))
      .catch(error => reject(error));
  });
}

export function loadProviders() { // this function pieces everything together and is exported
  return (dispatch) => {
    dispatch(requestProviders());

    return sendProvidersRequest()
      .then(data => dispatch(loadProvidersSuccess(data)))
      .catch(error => dispatch(loadProvidersFailure(error)));
  };
}
```
* If you need to get a piece of state inside an action, do so as follows:
```javascript
export function loadProviders() {
  return (dispatch, getState) => { // add getState here
    const accessToken = getState().auth.accessToken; // this will get the project's accessToken state

    dispatch(requestProviders());

    return sendProvidersRequest(accessToken) // pass in the piece of state here
      .then(data => dispatch(loadProvidersSuccess(data)))
      .catch(error => dispatch(loadProvidersFailure(error)));
  };
}
```
### Reducers
* Combine all reducers in `src/reducers/index.js`:
  ```javascript
    import { combineReducers } from 'redux';
    import { routerReducer } from 'react-router-redux';

    import authReducer from './auth';

    const rootReducer = combineReducers({
      routing: routerReducer,
      auth: authReducer
      // add more reducers here
    });

    export default rootReducer;
  ```
* Reducers should be set up as follows:
  ```javascript
    import * as types from '../actions/types';
    
    const defaultState = { providers: [], loadProviders: { isLoading: false, loadStatus: null } };

    function providers(state = defaultState, action) {
      switch (action.type) {
      ...
      case types.LOAD_PROVIDERS_SUCCESS:
        return {
          ...state,
          providers: action.providers,
          loadProviders: { isLoading: false, loadStatus: 'success' } 
        };
      ...
      default:
        return state;
      }
    }

    export default providers;
  ```

## Routes
* Routes live in `containers/Root.js`
* Use `<PrivateRoute />` for routes that require authentication
* Use push-state URLs over hash-based URLs, unless needed

## Testing
* Tests live in `src/__tests__`
* Test mocks live in `src/__mocks__`
* Use [Enzyme](https://github.com/airbnb/enzyme) and [Jest](https://jestjs.io/) for tests

## Resources
* [React](https://reactjs.org/)
* [Redux](https://redux.js.org/)
* [SASS](https://sass-lang.com/)
* React DevTools for [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) or [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)