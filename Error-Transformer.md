Promise provide a nice way to handle errors, you can safely throw an error in a promise chain.

As mentioned in [JSON API](./JSON-API), VIO shows the actual error code and message only if it's an instance of `ExpectedError`. Otherwise what a user get is code `-1` and message `"Unknown error"`.

It could be more friendly to end user without increasing the risk of internal information from being exposed:

```ts
let router = new Router(app);

router.errorTransformer = error => {
    if (error instanceof ExpectedError) {
        return error;
    }

    if (error instanceof Error) {
        if (/Sequelize/.test(error.name)) {
            return new ExpectedError(23333, 'Database error');
        }
    }
};
```

VIO will only log non-`ExpectedError` error (after being transformed), you may need to log important information for this case.