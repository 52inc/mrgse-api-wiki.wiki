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

// Auth object to use for login with credentials for tokenID.
const authRef = firebase.auth();

```

2. Using provided email and password you can sign in with Firebase SDK to retrieve your user `tokenID`.

```typescript
const authRef = firebase.auth();
const userCred: UserCredential = await authRef.signInWithEmailAndPassword("your-email@example.com", "your-password");
const tokenID: string = await userCred.user.getIdToken();

```

### HTTPS Endpoint Auth

To authenticate with the exposed https endpoints you will need your user `tokenID`. To successfully call endpoints pass the `tokenID` in the `Authorization` header like so:

```typescript
const headers = {
  'Authorization': 'Bearer <tokenID>',
  'Content-Type': 'application/json'
},
```

### Change Password

To change password you will need to login with the Firebase SDK and call the proper method:

```typescript
// Get proper credentials
const authRef = firebase.auth();
const userCred: UserCredential = await authRef.signInWithEmailAndPassword("your-email@example.com", "your-password");
const tokenID: string = await userCred.user.getIdToken();

// Call update password method
authRef.currentUser.updatePassword("your-new-password")
  .then(res => console.log('Password changed:', res));
});

```