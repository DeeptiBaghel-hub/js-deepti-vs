# Authentication Project Setup

## Components
- Express for HTTP routing and middleware.
- Mongoose for MongoDB models.
- Passport and a local strategy for authentication.
- Express Session for session state.
- Passport Local Mongoose when using its model helpers.
- Connect Flash if temporary redirect messages are needed.

## Middleware and strategy order

```js
app.use(express.urlencoded({ extended: true }));
app.use(session(sessionConfig));
app.use(flash()); // optional
app.use(passport.initialize());
app.use(passport.session());

passport.use(User.createStrategy());
passport.serializeUser(User.serializeUser());
passport.deserializeUser(User.deserializeUser());

app.use("/", authRouter);
```

Connect to MongoDB and define/export the user model before configuring its Passport strategy. Register middleware before routes that depend on it. Load secrets and database URLs from environment configuration; exclude `.env` and `node_modules/` in `.gitignore`. Check package-version documentation and use a production session store and secure cookie configuration before deployment.
