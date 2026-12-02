# Logout Flow

With Passport versions that use the callback form:

```js
router.post("/logout", function (req, res, next) {
  req.logout(function (error) {
    if (error) return next(error);
    return res.redirect("/");
  });
});
```

The logout API is version-dependent; check the installed Passport documentation. Prefer a state-changing HTTP method for logout rather than a plain GET link. After logout, a protected route should reject the request. Test that the session no longer represents an authenticated user.
