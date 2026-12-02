# Passport Local Strategy

A local strategy authenticates with application credentials, commonly username and password. With Passport Local Mongoose, a common setup is:

```js
passport.use(User.createStrategy());
```

A route can invoke the configured strategy:

```js
router.post("/login", passport.authenticate("local", {
  successRedirect: "/profile",
  failureRedirect: "/login"
}));
```

Ensure the form field names match the strategy configuration. Failed authentication must not grant access. Refer to the installed package versions for exact APIs and options.
