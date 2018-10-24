## Authentication

### Initial Application Setup/Auth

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


// Init firebase app
firebase.initializeApp(config);

// Auth object we can use elsewhere to login with credentials for greater permissions.
const authRef = firebase.auth();

```

2. Using provided email and password you can sign in with Firebase SDK to retrieve your user `tokenID`.

```typescript
authRef.signInWithEmailAndPassword("your-email@example.com", "your-password")
  .then((result: UserCredential): Promise<any> => result.user.getIdToken())

```

### HTTPS Endpoint Auth

To authenticate with the exposed https endpoints you will need your user `tokenID`. To successfully call endpoints pass the `tokenID` in the `Authorization` header like so:

```typescript
const headers = {
  'Authorization': `Bearer ${tokenID}`,
  'Content-Type': 'application/json'
},
```
