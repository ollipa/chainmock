# Partial argument matching

Chainmock provides several methods for matching argument in function calls and awaits. These methods are more flexible than exact matching methods, as they allow you to match specific arguments without caring about others.

The `match_args_*` methods are more flexible than their exact matching counterparts:

- They only check for the presence of specified arguments, ignoring any additional arguments.
- You can match just positional arguments, just keyword arguments, or both.
- The order of positional arguments matters, but unspecified arguments are ignored.
- Perfect for cases where you only care about specific arguments being present.

Compare these approaches:

```python
#! remove-prefix
# Exact matching - this will fail because it expects exact arguments
>>> teapot = Teapot()
>>> mocker(teapot).mock("add_tea").called_last_with("green")
<chainmock._api.Assert object at ...>
>>> teapot.add_tea("green", loose=False)  # This fails the exact match
>>> State.teardown() #! hidden
Traceback (most recent call last):
  ...
AssertionError: expected call not found.
Expected: Teapot.add_tea('green')
...Actual: Teapot.add_tea('green', loose=False)

```

```python
#! remove-prefix
# Argument matching - this will pass because it only checks for "green"
>>> teapot = Teapot()
>>> mocker(teapot).mock("add_tea").match_args_last_call("green")
<chainmock._api.Assert object at ...>
>>> teapot.add_tea("green", loose=False)  # This passes the argument match
>>> State.teardown() #! hidden

```

There are multiple matching methods available that allow you to match arguments in different ways:

- Match arguments in all calls to the mocked function.
  - All calls must match the specified arguments.
- Match arguments to any call to the mocked function.
  - At least one call must match the specified arguments.
- Match arguments in the last call to the mocked function.

There also exists async versions of these methods that will check for arguments in awaits instead of calls.

## Checking consecutive calls

Use `called_with` to check the full argument list for a call and `match_args_call` to check only the arguments you care about. Each expectation matches a separate call. You can add expectations to the same mock as the test proceeds.

```python
#! remove-prefix
>>> teapot = Teapot()
>>> tea = mocker(teapot).mock("add_tea")
>>> tea.called_with("oolong")
<chainmock._api.Assert object at ...>
>>> teapot.add_tea("oolong")
>>> tea.match_args_call(loose=True)
<chainmock._api.Assert object at ...>
>>> teapot.add_tea("black", loose=True)
>>> State.teardown() #! hidden

```

As with `has_calls`, other calls can come before or after the sequence. A call between the two expected calls would break the sequence. To check the total number of calls as well, chain `call_count(2)`.

For async mocks, `awaited_with` and `match_args_await` check consecutive awaits. The order of awaits can differ from the order of calls, so Chainmock tracks the two sequences independently.

!!! note

    For more information, please see also [API reference](../api_reference.md). It contains more examples and extensive documentation about every method and function available in Chainmock.
