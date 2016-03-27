# The current situation

## Definitions

  - **Generalization** todo
  - **Ground** An argument is ground if it does not contain variables.
  - **Partial term** A synonym of non-ground term?
  - **Steadfast** A predicate is steadfast if call-time instantiation of output arguments (i.e., ones marked with instantiation pattern `-`) does not change the semantics of the goal.

## Type

  - 

## Instantiation patterns

  - `++` Argument is bound to an instance of the indicated type at call-time.
    - E.g., `sort(++, -)` in case partial lists cannot be sorted.
  - `+` Argument is instantiated at call-time to a term that satisfies the type.
    - This does not imply that the argument is ground, e.g., the term `[_]` is a list although its only member is unbound.
    - `X` is a generalization of at least one instance of the type.  If the term is `any` then `X` can also be a variable.
    - Some people call such an argument "input".
  - `-` Argument may be bound or unbound at call-time.
    - If the argument is unbound at call-time, the predicate behaves as if the argument is unbound and is then unified with that term after the goal succeeds.  E.g., the goal `findall(X, Goal, [T])` is good style and equivalent to `findall(X, Goal, Xs), Xs = [T]`.  (The ISO standard dictates that `findall(X, Goal, 1)` raises a type_error exception, breaking this semantic relation. SWI-Prolog does not follow the standard here.)
    - Determinism declarations assume that the argument is a free variable at call-time.  For the case where the argument is bound or involved in constraints, `det` effectively becomes `semidet` and `multi` effectively becomes `nondet`.
    - Some people call such an argument "output".
  - `--` Argument is unbound at call-time.
    - Used for output arguments that cannot be predicted by the caller, such as predicates that return a handle to a newly created object (e.g., `open/3` creates a stream and returns a stream handle).
    - Used by predicates for which steadfast behavior of mode `-` cannot be guaranteed.
  - `?` Argument is bound to a partial term of the indicated type at call-time.  Note that a variable is a partial term for any type.
  - `:` Argument is a meta-argument.  Implies `+`.
  - `@` Argument will not be further instantiated than it is at call-time.
    - Used for arguments that only need to be observed but not altered, such as type tests.
  - `!` Argument contains a mutable structure that may be modified using `setarg/3` or `nb_setarg/3`.

## Modes

  - `det` Succeeds exactly once without a choice point
  - `semidet` Fails or Succeeds exactly once without a choice-point
  - `failure` Always fails
  - `nondet` No constraints on the number of times the predicate succeeds and whether or not it leaves choice-points on the last success.
  - `multi` As `nondet`, but succeeds at least one time. 

# Why mode lines cannot be used for automated typechecking today

## Human-readable abbreviations

`?X` is often used to denote "either `-X` or `+X`", as such abbreviating 2^N mode lines (where N is the number of `?X` arguments).  For instance `atom_concat(?,?,?)` abbreviates 8 mode lines.  The problem is that only 7 out of these implicit 8 mode lines are correct.  ATM an automated mode line processor cannot figure this human convention out.

## Call-time modification of modes

  - If `foo(-)` is `det` then `X = bar, foo(X)` is `semidet`.
  - If `foo(-)` is `multi` then `X = bar, foo(X)` is `nondet`.

I'm not sure whether automated mode line processors can figure this out.

http://swi-prolog.996271.n3.nabble.com/pldoc-how-to-specify-predicates-with-arguments-unbound-td15014.html