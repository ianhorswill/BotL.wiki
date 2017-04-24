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

## Control Flow
- `,`
> "and"; `P, Q` runs `P` and runs `Q` iff `P` succeeds; returns the result of `Q`

> analogous to `&&` in C/C++

- `|`
> "or"; `P | Q` runs `P` and runs `Q` iff `P` fails

> analogous to `||` in C/C++

- `!`
> Prunes choicepoints back to the state before the call to the surrounding predicate. Thus, any attempt to backtrack over `!` will fail the surrounding predicate or disjunction.

> N.B., this is different semantics than Prolog. BotL treats a disjunction (the `|` operator) as a call to a new, anonymous predicate. So, `!` commits the current disjunction, not the entire surrounding predicate.

- `->`
> "if statements"; `P -> Q | R` is true if `P, Q` or if `not P, R`

> equivalent to `(P, !, Q) | R`

- `once(Query)`
> true when Query succeeds, but will not restart

> equivalent to `(Query, !) | fail`

- `ignore(Query)`
> runs Query and always succeeds

> equivalent to `(Query, !) | true`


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
- 