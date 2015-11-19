The EitherT transformer, `aka::trans::either`, adds either values to a monad. The base type, `aka::either`, provides either computation logic on its own.

## Structures
The EitherT transformer is a monad, functor, and applicative functor.

## Running

#### `Either::either(m, leftCallback, rightCallback)`
Perform a continuation computation `m` and invoke `leftCallback` for `left` results and `rightCallback` for `right` results.

```js
const Either = requre('akh').either

const c = Either.of(3)
        .map((x) => -x);

Either.either(c, console.error, console.log); // logs: -3
```

#### `EitherT::eitherT(m, leftCallback, rightCallback)`
Same as `Either::either` but for transformed types


## Either Interface

#### `Either.right(x)`
#### `EitherT(m).right(x)`
Construct a right value. 

This is the same as `of` since right values are considered the normal case. 

#### `Either.left(x)`
#### `EitherT(m).left(x)`
Construct a left value.

Left values are considered the error case and do not have `map` or `chain` applied to them.

```js
const c = Either.left(3)
        .map((x) => -x);

Either.either(c, console.error, console.log); // errors: 3
```