# The current situation

## Instantiation patterns

  - `++` Argument is ground at call-time, i.e., the argument does not contain a variable anywhere.
  - `+` Argument is fully instantiated at call-time, to a term that satisfies the type. This is not necessarily ground, e.g., the term [_] is a list, although its only member is unbound.
  - `-` Argument is an output argument. It may be unbound at call-time, or it may be bound to a term. In the latter case, the predicate behaves as if the argument was unbound, and then unified with that term after the goal succeeds. For example, the goal findall(X, Goal, [T]) is good style and equivalent to findall(X, Goal, Xs), Xs = [T]3 Determinism declarations assume that the argument is a free variable at call-time. For the case where the argument is bound or involved in constraints, det effectively becomes semidet, and multi effectively becomes nondet.
  - `--` Argument is unbound at call-time. Typically used by predicates that create `something' and return a handle to the created object, such as open/3 which creates a stream.
  - `?` Argument is bound to a partial term of the indicated type at call-time. Note that a variable is a partial term for any type.
  - `:` Argument is a meta-argument. Implies +.
  - `@` Argument will not be further instantiated than it is at call-time. Typically used for type tests.
  - `!` Argument contains a mutable structure that may be modified using `setarg/3` or `nb_setarg/3`.


http://swi-prolog.996271.n3.nabble.com/pldoc-how-to-specify-predicates-with-arguments-unbound-td15014.html