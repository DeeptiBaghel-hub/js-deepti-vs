# Password Hashing and Salting

Never store passwords in plain text. Passwords should be processed with a purpose-built password-hashing mechanism, and login should verify a submitted password against the stored hash rather than compare plaintext database fields.

A Passport Local Mongoose schema can use its plugin:

```js
userSchema.plugin(passportLocalMongoose);
```

Use a maintained library and its documented configuration. Do not implement password hashing yourself or commit real credentials. Hashing is intentionally one-way; it is distinct from reversible encryption. The exact scheme and parameters depend on the library and current security requirements.
