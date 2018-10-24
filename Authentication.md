## Authentication

1. Initialize application with Firebase SDK and your configuration credentials.

```typescript
const config = {
    apiKey: "<API_KEY>",
    authDomain: "<PROJECT_ID>.firebaseapp.com",
    databaseURL: "https://<DATABASE_NAME>.firebaseio.com",
    storageBucket: "<BUCKET>.appspot.com",
    projectId: '<PROJECT_ID>',
    messagingSenderId: '<MESSAGE_ID>'
};
const settings = {
    timestampsInSnapshots: true // Suppress DateTime warning in console...
};


// Init firebase app
firebase.initializeApp(config);
export const authRef = firebase.auth();
export const db: Firestore = firebase.firestore();

// Apply settings
db.settings(settings);

```

2. Using provided email and password you can sign in with Firebase SDK to retrieve your user `tokenID`.

```typescript
authRef.signInWithEmailAndPassword("your-email@example.com", "your-password")
  .then((result: UserCredential): Promise<any> => result.user.getIdToken())

```