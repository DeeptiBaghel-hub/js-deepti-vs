# Protected Routes

A protected route checks the request's authentication state before running its final handler.

```js
router.get("/profile", isLoggedIn, function (req, res) {
  res.render("profile", { user: req.user });
});
```

Express runs `isLoggedIn` first. If it calls `next()`, the profile handler runs; if it redirects or sends a response, the handler does not run. Keep registration and login form pages public so a visitor can begin authentication.

Test by signing out and entering `/profile` directly, then signing in and trying again. Route protection must be enforced on the server, not merely by hiding a link in the page.
