# VIO Wiki

## Basic Usage

See https://github.com/vilic/vio-minimum-demo.

## Handlebars Layout

Using view engine extensions is just like what it should be. Taking [handlebars-layout](https://github.com/vilic/handlebars-layout) as an example:

```ts
import * as Handlebars from 'handlebars';
import * as HandlebarsLayout from 'handlebars-layout';

HandlebarsLayout.register(Handlebars);
```

## JSON API

VIO can be used to back an API server:

```ts
let router = new Router(app, {
    routesRoot: Path.join(__dirname, 'routes'),
    prefix: '/api',
});
```

Data returned in an API handler will be wrapped in field `data` of the JSON response. For example:

**routes/default.ts**

```ts
import { Controller, get } from 'vio';

export default class extends Controller {
    @get()
    static test() {
        return {
            name: 'vio'
        };
    }
}
```

Sending request to `/api/test` will get:

```json
{
    "data": {
        "name": "vio"
    }
}
```

If any error occurs, it will result in something like this:

```json
{
    "error": {
        "code": -1,
        "message": "Unknown error"
    }
}
```

If the error thrown is an instance of `APIError`, the output JSON would have `code` and `message` based on the `APIError` object. If it's not, the `code` would always be `-1` and the `message` would always be `"Unknown error"`. Of course, it will log server-side about what's really going on.

This could protect internal information from being exposed accidentally.

Besides `data` and `error` field, another response field `location` is built-in as a universal instruction of redirecting client-side.

To send such a instruction, return an instance of `JSONRedirect`:

```ts
return new JSONRedirection('/sign-in');
```

Or if what you really want is just a 302 redirection:

```ts
return new Redirection('/api/new-place');
```