# Passport.js

Passport is Express authentication middleware. It delegates credential verification to a configured strategy and can maintain an authenticated identity using sessions.

Install the packages selected for the project, for example:

```bash
npm install passport passport-local passport-local-mongoose express-session
```

The user model, strategy, session middleware, and routes must be configured consistently. Package APIs can vary by version; use the documentation matching the installed versions. Passport does not replace application authorization checks or secure handling of secrets.
