# Authentication Middleware

A reusable Passport middleware can guard routes:

```js
function isLoggedIn(req, res, next) {
  if (req.isAuthenticated()) return next();
  return res.redirect("/login");
}
```

Use it as a function reference in the route:

```js
router.get("/profile", isLoggedIn, profileController);
```

The middleware either continues with `next()` or ends the response with a redirect. Do not call `isLoggedIn()` while defining the route. Passport's request helpers are available only after the relevant Passport middleware has been registered.
