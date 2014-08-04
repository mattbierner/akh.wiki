Akh monad transformers are functions that take a monad and return a new monad.

## General Transformer Interface

#### `M.inner`
The type of the inner monad passed to the transformer.

```
var M = StateT (List);
M.inner === List;

var M = ErrorT (StateT (List));
M.inner === StateT (List);
M.inner.inner === List;
```

#### `M.lift()`
Lift an operation from the inner monad so that it can be performed in the transformed monad.

```
var M = ErrorT (State);

// To read/write the state
M.lift (State.get);
M.lift (M.inner.get); 

// Adding operations to transformed monad
M.get = M.lift (State.get);
M.modify = M.lift <\ M.inner.modify; 
```
Lift can be used on both the type and instances.

```
// These are the same
M.lift(...);
M.of(2).lift(...); // note that this effectively discards the instance 
```

#### `M.liftInner()`
When dealing with a larger stack of monad transformers, lifting though multiple levels with `lift` can be tedious. `liftInner` lifts from inner monad transformers without referencing them directly.

```
var M = ErrorT (StateT (StateT State));

// To read/write the first state.
M.lift (M.inner.get); 

// To read/write the middle state
M.liftInner (M.inner.get);

// To read/write the innermost state.
// `liftInner` can be chained 
M.liftInner.liftInner (M.inner.inner.get);
```

[m-lift]: http://en.wikibooks.org/wiki/Haskell/Monad_transformers#lift