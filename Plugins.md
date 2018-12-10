# Plugins
## "Value like" plugins
Some types behave like values. For example [decimal.js](https://github.com/MikeMcl/decimal.js/) can be used in place of "number" but is still an object.
To overwrite the default equality check for objects, you can write a "value like" plugin.

Implement this interface and add an instance of your plugin using the "[withPlugin](https://github.com/HohensteinGroup/ChangeChecker/wiki/ChangeChecker-API-Documentation#withplugin)" instance method.
```ts
export interface IValueLikePlugin<T> {
    name: string;
    isMatch: (instance: any) => instance is T;
    isValueLikePlugin: true;

    clone: (context: ICloneContext, instance: T) => T;
    equals: (left: T, right: T) => boolean;
```

To tell the type system that your "value like" should be no longer an [DiffObject](https://github.com/HohensteinGroup/ChangeChecker/wiki/Diff-structures#objectdiff) in the diff you have to extend the "IValueLikeRegistry" interface using [declaration mergin](https://www.typescriptlang.org/docs/handbook/declaration-merging.html).
```ts
declare module "./types" {
    export interface IValueLikeRegistry {
        decimal: Decimal;
    }
}
```