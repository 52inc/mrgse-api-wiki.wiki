## Authentication

Initialize application with Firebase SDK and your configuration credentials.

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

Using provided email and password you can sign in with Firebase SDK.