The default custom error views folder name is `"error"`. Subsites (determined by the uppermost folders in `routesRoot`) can have separate error views.

The filename of an error view should follow the status code, and "wild x" is supported. For example, you may have error view file named `500.hbs`, `50x.hbs` and `5xx.hbs` if your `viewsExtension` is set to `.hbs`.
