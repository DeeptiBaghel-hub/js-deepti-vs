# Login Flow

1. The user submits the login form.
2. Express parses the request body.
3. Passport's local strategy verifies the submitted credentials.
4. On success, Passport establishes authenticated session state and the app redirects to the profile.
5. On failure, the app returns to the login page or displays a suitable message.

```js
router.post("/login", passport.authenticate("local", {
  successRedirect: "/profile",
  failureRedirect: "/login"
}));
```

Ensure invalid credentials never reach protected handlers. Use the strategy/library's password verification; do not query for a plaintext password match.
