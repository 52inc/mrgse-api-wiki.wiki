## Create User

To create a user you first need an [[organization|createOrganization]] to attach them to. Once you have an organization ID you can use your firebase user tokenID to send an authenticated to the `/createUser` endpoint. 

## Example

(You can sign in with your email [[credentials to retrieve your tokenID|authentication]].)

```typescript
const userData = {
  email: 'user1@example.com',
  password: '<USER_PASSWORD>',
  organizationID: '<YOUR_ORG_ID>'
};

// Helper function to build request data
const requestObj = (tokenID: string) => ({
  method: 'post',
  body: JSON.stringify(userData),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
});


const apiBaseURL = "<PROJECT_ID>.firebaseapp.com";

fetch(apiBaseURL.concat('/createUser'), requestObj(tokenID))
  .then((res) => res.json())
  .then((json) => console.log(json));

```