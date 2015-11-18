`akh::base`

## Generic Binary Operations
These operations are the same as `M.op`, but they get the type from the arguments instead of from `M`. 

#### `chain(m, f)`
Chain `f` onto monad `m`, getting monad type from `m`.

#### `map(f, m)`
Map `f` over functor `m`, getting functor type from `m`.

#### `ap(f, a)`
Apply applicative `f` over `a`, getting applicative type from `f`.

#### `concat(a, b)`
Concat Semigroups `a` and `b`, getting type from `a`.


## Monad Lifting

#### `liftM(f, m)`
Lift unary function `f` to a monad, getting arguments from monadic value `m`.

```js
List.runList(
    liftM((x) => x * 2, List.of(3)); // 6
```

#### `liftM2(f, m1, m2)`
Lift binary function `f` to a monad, getting arguments from monadic values.

```js
List.runList(
    liftM2((x, y) => x * y,
        List.zero
            .concat(List.of(1))
            .concat(List.of(2)),
         List.zero
            .concat(List.of(3))
            .concat(List.of(4))); // [3, 4, 6, 8]
```

## Applicative Lifting

#### `liftA(f, a)`
Lift unary function `f` to an applicative, getting argument from applicative value.

#### `liftM2(f, a1, a2)`
Lift binary function `f` to an applicative, getting arguments from applicative values.


## Monad Sequencing

#### `next(p, q)`
Chain `p`, discard the result and then perform `q`.


#### `sequencea(arr)`
Perform a sequence of one or more operations stored in array-like `arr` left to right. Complete with result of last.

#### `sequence(...args)`
Perform a sequence of one or more computations from arguments left to right. Complete with result of last.
