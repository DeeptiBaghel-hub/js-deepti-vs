# Registration Flow

A typical Passport Local Mongoose registration route creates an account, then optionally logs in the new user:

```js
router.post("/register", async function (req, res, next) {
  try {
    const user = await User.register(
      new User({ username: req.body.username }),
      req.body.password
    );
    req.login(user, function (error) {
      if (error) return next(error);
      return res.redirect("/profile");
    });
  } catch (error) {
    return next(error);
  }
});
```

Validate required fields, handle duplicate usernames and errors, and avoid exposing sensitive error details. The video mentions a registration form with username, password, and a secret field; the purpose and validation of that extra field must be established from the actual application rather than assumed. Never store passwords in plaintext.
