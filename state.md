The state transformer, `aka::trans::state`, layers state over a monad. The base type, `aka::state`, provides stateful computations its own.

## Structures
The state transformer is a monad, monoid, functor, and applicative functor.

## Running

#### `State::runState(m, s)`
Perform a stateful computation `m` with state `s` and return state, value pair.

```js
const State = require('akh').state;

const c = State.of(1)
    .chain(x => State.modify(s => s + x))
    .chain(x => State.of('val'));

runState(c, 's'); // {'x': 'val', 's': 's1'};
```

#### `State::evalState(m, s)`
Perform a stateful computation `m` with state `s` and return value.

```js
evalState(c, 's'); // 'val'
```

#### `State::runState(m, s)`
Same as `State::runState` but for transformed types.

#### `StateT::evalStateT(m, s)`
Same as `State::evalState` but for transformed types.

#### `State::execState(m, s)`
Same as `State::execState` but for transformed types.


## State Interface
All state operations and methods are defined on both the type and its instances.

#### `M.get`
Get the current state.

#### `M.put(s)`
Set the current state to `s`.

#### `M.modify(f)`
Modify the current state with `f` that maps the current state to a new state.

