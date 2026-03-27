# Welcome to the Gubbchat Wiki

**Gubbchat** is a real-time messaging board built with Firebase.



---

## About the Project

Gubbchat lets users post messages, react to them, and interact in real time. Users can sign in with Google to post under their own name, or post anonymously.  

Conceptualizing the idea:  
![Skiss Gubbchat](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/blob/main/skiss-gubbchat.jpg)

![Mockup Gubbchat](https://raw.githubusercontent.com/Dunderblixt/gritsquare-gubbgruppen-fe25/main/Mockup%20Gubbchat.jpg)
---
## Firebase setup
```js
import { initializeApp } from "https://www.gstatic.com/firebasejs/9.22.1/firebase-app.js";
import { getAuth } from "https://www.gstatic.com/firebasejs/9.22.1/firebase-auth.js";

const firebaseConfig = {
  apiKey: "AIzaSyASUiN6n-p9_B9Ruox6l3ZmW6qbQx3kRgY",
  authDomain: "flaskpost-8adcc.firebaseapp.com",
  projectId: "flaskpost-8adcc",
  storageBucket: "flaskpost-8adcc.firebasestorage.app",
  messagingSenderId: "75468522109",
  appId: "1:75468522109:web:6a69184654f1cea857e714",
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

export { app, auth };
```
---
## Features

All features are documented on the [[Features]] page.

---

## Contributing

See [CONTRIBUTING.md](https://github.com/Dunderblixt/gritsquare-gubbgruppen-fe25/blob/main/CONTRIBUTING.md) for guidelines.

--- 
## Credits
For a comprehensive list of contributions, see the [[Credits]] page.
