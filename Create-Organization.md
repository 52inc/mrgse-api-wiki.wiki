## Create Organization

To create an organization you can use the `/createOrganization` https endpoint.

## Example

(You can sign in with your email [[credentials to retrieve your tokenID|authentication]].)

```typescript
// Authenticate as admin
const authRef = firebase.auth();
const userCred: UserCredential = await authRef.signInWithEmailAndPassword("your-email@example.com", "your-password");
const tokenID: string = await userCred.user.getIdToken();

// 'name' and 'passcode' fields required. 
// Users use the passcode to join the organization while setting up.
const testOrg = {
  name: 'Your New Organization',
  passcode: '<PASSCODE>',
  logoUrl: 'https://photos.com/example' // Optional field for image of org logo.
};

// Example request data
const requestObj = {
  method: 'post',
  body: JSON.stringify({ organization: testOrg }),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
};

const apiBaseURL = "<PROJECT_ID>.firebaseapp.com";

// Call the https endpoint
fetch(apiBaseURL.concat('/createOrgURL'), requestObj)
  .then((response) => console.log(response))
  .catch((err: FirebaseError) => console.log(err));

```