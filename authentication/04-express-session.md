# Express Session

Express Session provides server-side session support across HTTP requests. Passport can use it to restore the authenticated user after a successful login.

```js
const session = require("express-session");

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false
}));
```

Register session middleware before Passport's session middleware and routes that depend on it. Use a strong secret from environment/configuration, never a committed literal secret. The default in-memory session store is intended for development, not production; configure an appropriate production store and cookie settings for deployment.
