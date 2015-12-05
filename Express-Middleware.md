VIO can be considered as an "endware" of express, so the express middleware you are familiar with still work as they were.

Just `use` them before passing express `app` to VIO `Router`.

```ts
import * as express from 'express';
import * as bodyParser from 'body-parser';
import { Router } from 'vio';

let app = express();

app.use('/static', express.static('/static'));
app.use(bodyParser.json());

let router = new VIO.Router(app);

app.listen(1337);
```