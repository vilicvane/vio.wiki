## Permission

VIO provides an easy, yet extendable way to manage permissions. And the core is `Permission` and `PermissionDescriptor`.

`Permission` is not defined by VIO and could be any type based on your needs. `PermissionDescriptor` is an abstract class, and you'll need to extends it, and implement `validate` method that matches your own-defined `Permission`.

Generally speaking: `Permission` is what a user has, it could be a simple string, as well as a more complex object containing roles and detailed privileges. And `PermissionDescriptor` describes how a permission could be sufficient.

For example:

```ts
export type DemoPermission = string;

export class DemoPermissionDescriptor extends PermissionDescriptor<DemoPermission> {
    constructor(
        public name: DemoPermission
    ) {
        super();
    }
    
    validate(permission: DemoPermission): boolean {
        return permission == this.name;
    }
    
    static user = new DemoPermissionDescriptor('user');
    static admin = new DemoPermissionDescriptor('admin');
}
```

## User Provider

A user provider is like a middleware in express that takes care about how a request matches to a specific user. It has two methods: `get` and `authenticate`. Method `get` is used to get the active user from session, and method `authenticate` is used to get the user by authenticating with given credentials.

Whether VIO would call `get` or `authenticate` is determined by `authentication` in route options, and you can certainly do much more than username/password authentication inside user provider. Consider SMS verification as a permission privilege. 

A fake user provider could be like this:

```ts
export class DemoUserProvider implements UserProvider<RequestUser<DemoPermission>> {
    get(req: ExpressRequest): Promise<RequestUser<DemoPermission>> {
        return Promise.resolve({
            permission: 'user'
        });
    }
    
    authenticate(req: ExpressRequest): Promise<RequestUser<DemoPermission>> {
        // do some authentication...
        // let username: string = req.body['username'];
        // let password: string = req.body['password'];
        
        return Promise.resolve({
            permission: 'user'
        });
    }
}
```

## Configure User Provider

```ts
router.userProvider = new DemoUserProvider();
```

## Specify Route Permission Descriptor

```ts
export default class extends Controller {
    @get({
        permission: DemoPermissionDescriptor.user
    })
    static foo() {
        // ...
    }
}
```
