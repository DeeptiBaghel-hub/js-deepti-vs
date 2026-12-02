# Session Management

Typical middleware order:

```js
app.use(express.urlencoded({ extended: true }));
app.use(session(sessionConfig));
app.use(passport.initialize());
app.use(passport.session());
```

Body parsing reads form submissions; session middleware establishes `req.session`; Passport initialization adds authentication behavior; Passport session middleware restores a user from the session. Register these before authentication routes.

A successful login establishes authenticated session state. Logout must clear that state. Configure cookie security and a production session store appropriately for the deployment environment.
