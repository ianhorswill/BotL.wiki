# Built-in Predicates

## Trivial
- `true`
> Always true.
- `fail`
> Always false

## Comparisons
- `X = Y`
> True when X and Y are identical; unifies one to the other when one is a var
- `X != Y`
> True when X and Y are not identical.
- `X < Y` `X =< Y` `X > Y` `X >= Y`
> True when arguments are numbers with the specified relationships.

## Testing
### Types
Self-explanatory
- `integer(X)`
- `float(X)`
- `number(X)`
- `string(X)`
- `symbol(X)`

### Binding
- `var(X)`
> true when X has not been instantiated (i.e., has not been given a value)
- `nonvar(X)`
> opposite of `var(X)`

### Metapredicates
- `not Query`
> runs `Query`; if `Query` succeeds, `not Query` fails, and vice versa