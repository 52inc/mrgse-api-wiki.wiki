## Create User

To create a user you first need an [[organization|createOrganization]] to attach them to. Once you have an organization ID you can use your firebase user tokenID to send an authenticated to the `/createUser` endpoint. 

## Example

(You can sign in with your email [[credentials to retrieve your tokenID|authentication]].)

```typescript
const requestObj = (tokenID: string) => ({
  method: 'post',
  body: JSON.stringify(testUser),
  headers: {
    'Authorization': `Bearer ${tokenID}`,
    'Content-Type': 'application/json'
  }
});

```