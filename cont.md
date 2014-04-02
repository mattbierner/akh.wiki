The [ontinuation][cont] transformer, `aka::trans::cont`, layers continuation control over a monad. The base type, `aka::cont`, provides continuation control on its own.

## Structures
The continuation transformer is a monad, functor, and applicative functor.

## Running

#### `Cont::runCont(m, k)`
Perform a continuation computation `m` and complete with outer continuation `k`.

```
with
    import 'akh::cont' {runCont of callcc}
in {

var c = of(3)
        .callcc(\k ->
            k(4).map(+, 1))
        .map(--);

runCont(c, console.log); // logs: -4
}
```

#### `DontT::runContT(m, k)`
Same as `DContT::runDCont` but for transformed types


## Continuation Control Interface
All Cont operations and methods are defined on both the type and its instances.

#### `M.callcc(f)`
Reify the current continuation and pass it to `f`. `f` can invoke the continuation with a computation to continue execution, or return a computation directly to abort without calling the continuation. `f` may also capture the continuation `k` and invoke it multiple times with different values.