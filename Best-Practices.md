Below is a list of best practices for this repo. It includes React/Redux best practices and other code consistency rules.

## CODE BASE
* Use 2 space tabs
* Do not use single letter variables like `r` (instead use words like `result` to make the code more readable)
* Use camelcase for all javascript variables and filenames (ex. `providersList`)
* Use ES6 javascript specification
* Use semicolons
* Use `yarn` to handle dependencies

## REACT/REDUX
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


