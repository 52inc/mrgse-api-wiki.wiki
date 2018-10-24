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

// We can save and use a reference to the organizations collection.
const orgsRef: CollectionReference = db.collection('organizations');


/**
 * Assert that MRL admin can get their own created organizations (isOrgMRL flag == true).
 * @param {IOrgsByPermission} orgsByPermission - List of org IDs sorted by accessibility.
 * @returns {Promise<void>}
 */
const assertAdminGetOwnOrgs = (orgsByPermission: IOrgsByPermission): Promise<void> => {
  const assertion: string = 'MRL Admin can GET data from organizations they own:\n';

  return db.collection(`organizations/${orgsByPermission.allowed[0]}/items`).get()
    .then((data: QuerySnapshot) => assert(assertion, true))
    .catch((err: FirebaseError) => assert(assertion, false));
};

/**
 * Assert that MRL admin can UPDATE organizations with `isOrgMRL` flag.
 * @param {IOrgsByPermission} orgsByPermission - List of org IDs sorted by accessibility.
 * @returns {Promise<void>}
 */
const assertAdminCanUpdateOwnOrgs = (orgsByPermission: IOrgsByPermission): Promise<void> => {
  const assertion: string = 'MRL Admin can UPDATE own organizations:\n';
  const randomNum: number = Math.floor(Math.random() * 9999) + 1000;

  return orgsRef.doc(orgsByPermission.allowed[0]).update({ logoUrl: `http://random.com/${randomNum}` })
    .then(() => assert(assertion, true))
    .catch((err: FirebaseError) => assert(assertion, false));
};

/**
 * Assert that MRL admin can GET/LIST users in their own organizations.
 * @param {IOrgsByPermission} orgsByPermission - List of org IDs sorted by accessibility.
 * @returns {Promise<void>}
 */
const assertAdminCanViewUsersOwnOrgs = (orgsByPermission: IOrgsByPermission): Promise<void> => {
  const assertion: string = 'MRL admin can GET/LIST users in their own organizations:\n';

  return db.collection(`organizations/${orgsByPermission.allowed[0]}/users`).get()
    .then((data: QuerySnapshot) => assert(assertion, true))
    .catch((err: FirebaseError) => assert(assertion, false));
};


```