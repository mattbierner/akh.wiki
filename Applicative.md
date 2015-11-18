See [Fantasy Land's Applicative specification][fl]

## Applicative Interface

#### `f.ap(m)`
Apply `f` over `m`.

```js
List.runList(
     List.of((x) => x + 10))
        .ap(List.zero
            .concat(List.of(1))
            .concat(List.of(2))
            .concat(List.of(3))); // [11, 12, 13]
```

#### `f.ac(a)`
Same basic behavior as `ap`, but instead of directly applying `f` with `a`, `f` is curried with `a` and the curried function is returned. This allows using n-ary functions for `f` easily.

```js
List.runList(
     List.of((x, y) => x / y)
        .ac(List.of(10))
        .ap(List.of(2))); // [5]

List.runList(
     List.of((x, y) => x * y)
        .ac(List.zero
            .concat(List.of(1))
            .concat(List.of(2)))
        .ap(List.zero
            .concat(List.of(3))
            .concat(List.of(4))); // [3, 4, 6, 8]
```

## Derived
* [Functor](functor)


[fl]: https://github.com/fantasyland/fantasy-land#applicative