## Setup

Once you have initialized the firebase app you can get a reference to the Firestore database which has general permissions granted.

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
const orgsRef: CollectionReference = db.collection('organizations');
const passRef: CollectionReference = db.collection('passcodes');


```