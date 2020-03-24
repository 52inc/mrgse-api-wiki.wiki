## Create User

To delete a user send an authenticated request to the `/deleteUser` endpoint. 

_**NOTE: This cannot be undone**_

## Example

```typescript
// Authenticate as admin
const authRef = firebase.auth();
const userCred: UserCredential = await authRef.signInWithEmailAndPassword("your-email@example.com", "your-password");
const tokenID: string = await userCred.user.getIdToken();


// Example request data
const requestObj = {
  method: 'post',
  body: JSON.stringify({ id: "HD324kjsfUSl34 }),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
};


// URL For triggering http cloud functions
const apiBaseURL = "https://us-central1-mrg-production-8813d.cloudfunctions.net";


// Call the https endpoint
fetch(apiBaseURL.concat('/deleteUser'), requestObj)
  .then((res) => res.json())
  .then((json) => console.log(json)); 
  // response ex. { id: "HD324kjsfUSl34" }

```