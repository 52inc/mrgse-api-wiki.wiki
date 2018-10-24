## Create Organization

To create an organization you can use the `/createOrganization` https endpoint.

## Example

(You can sign in with your email [[credentials to retrieve your tokenID|authentication]].)

```typescript
// name and passcode fields required. 
// Users use the passcode to join the organization while setting up.
const testOrg = {
  name: 'Your New Organization',
  passcode: '<PASSCODE>',
  logoUrl: 'https://photos.com/example' // Optional field for image of org logo.
};

// Helper function to build request data
const requestObj = (tokenID: string) => ({
  method: 'post',
  body: JSON.stringify({ organization: testOrg }),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
});

const apiBaseURL = "<PROJECT_ID>.firebaseapp.com";

fetch(apiBaseURL.concat('/createOrgURL'), requestObj(tokenID))
  .then(() => assert(assertion, true))
  .catch((err: FirebaseError) => assert(assertion, false))
};

```