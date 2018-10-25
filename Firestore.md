## Setup

Once you have initialized the Firebase SDK you can get a reference to the Firestore database which has general permissions granted.

```typescript
const settings = {
  timestampsInSnapshots: true // Suppress DateTime warning in console...
};
export const db: Firestore = firebase.firestore();

// Apply settings
db.settings(settings);

```

## General Usage Examples

```typescript
// Authenticate as admin
const authRef = firebase.auth();
const userCred: UserCredential = await authRef.signInWithEmailAndPassword("your-email@example.com", "your-password");
const tokenID: string = await userCred.user.getIdToken();

// We can save and use a reference to the organizations collection.
const orgsRef: CollectionReference = db.collection('organizations');

// MRL Admin can GET data from organizations they own
const orgVendors = await db.collection(`organizations/${organizationID}/vendors`).get();

// MRL Admin can UPDATE own organizations
const orgUpdated = await orgsRef.doc(organizationID).update({ logoUrl: `http://random.com/${randomNum}` });

// MRL admin can GET/LIST users in their own organizations
const orgUsers = await db.collection(`organizations/${testUser.organizationID}/users`).get();


```