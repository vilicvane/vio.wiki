Using view engine extensions is just like what it should be. Taking [handlebars-layout](https://github.com/vilic/handlebars-layout) as an example:

```ts
import * as Handlebars from 'handlebars';
import * as HandlebarsLayout from 'handlebars-layout';

HandlebarsLayout.register(Handlebars);
```
