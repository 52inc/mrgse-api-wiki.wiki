## Create Organization

To create an organization you can use the `/createOrganization` https endpoint.

## Example

(You can sign in with your email [[credentials to retrieve your tokenID|authentication]].)

```typescript
const requestObj = (tokenID: string) => ({
  method: 'post',
  body: JSON.stringify({ organization: testOrg }),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
});

const apiBaseURL = "<PROJECT_ID>.firebaseapp.com";

authRef.signInWithEmailAndPassword(adminUser.email, adminUser.pass1)
  .then((result: UserCredential): Promise<any> => result.user.getIdToken())
  .then((tokenID: string) => fetch(apiBaseURL.concat('/createOrgURL'), requestObj(tokenID)))
  .then(() => assert(assertion, true))
  .catch((err: FirebaseError) => assert(assertion, false))
};

```