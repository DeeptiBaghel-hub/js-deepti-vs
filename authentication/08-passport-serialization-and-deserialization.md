# Passport Serialization and Deserialization

Serialization determines what user identifier is kept in the session after login. Deserialization uses that identifier on a later request to restore the user, commonly as `req.user`.

With Passport Local Mongoose, a typical configuration is:

```js
passport.serializeUser(User.serializeUser());
passport.deserializeUser(User.deserializeUser());
```

These functions depend on the session middleware and `passport.session()` being configured first. Confirm the model helpers and APIs against the installed library version.
