# Flash Messages

Flash messages are temporary feedback stored for a subsequent request, often after a redirect. They do not authenticate or authorize users.

With `connect-flash`, register it after session middleware:

```js
app.use(flash());
app.use(function (req, res, next) {
  res.locals.error = req.flash("error");
  res.locals.success = req.flash("success");
  next();
});
```

Set a message before redirecting:

```js
req.flash("error", "Invalid username or password");
return res.redirect("/login");
```

Templates can render the corresponding locals. Keep user-facing messages concise and avoid exposing internal errors or sensitive data.
