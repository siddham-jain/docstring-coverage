# Python

## Detecting Definitions
```
^(\s*)(async\s+)?def\s+(\w+)\s*\(          # function / method
^(\s*)class\s+(\w+)                          # class
^(\s*)@(\w+\.)*(\w+)                         # decorator (track, don't document)
```

Additional patterns to recognise:
- `@property` — treat the getter, setter, and deleter as a single documented unit.
- `@staticmethod` / `@classmethod` — still document like a regular method.
- `@overload` (typing) — document the implementation, not each overload stub.
- `@abstractmethod` — document in the abstract base; subclasses inherit.
- Nested functions (`def inner():` inside another def) — document if non-trivial.
- `__init__` — document on the class docstring OR on `__init__`, match project style.
- `__dunder__` methods — document `__init__`, `__enter__`, `__exit__`, `__call__`, `__getitem__`, `__iter__`, skip trivial ones like `__repr__` if they're one-liners.

## Docstring Formats

**Google style (default):**
```python
def calculate_distance(
    point_a: tuple[float, float],
    point_b: tuple[float, float],
) -> float:
    """Calculate the Euclidean distance between two 2D points.

    Args:
        point_a: The first point as (x, y).
        point_b: The second point as (x, y).

    Returns:
        The Euclidean distance between the two points.

    Raises:
        ValueError: If either point does not have exactly 2 coordinates.

    Example:
        >>> calculate_distance((0, 0), (3, 4))
        5.0
    """
```

Google style sections (use only when applicable):
- `Args:` — parameters
- `Returns:` / `Yields:` — return value / generator yields
- `Raises:` — exceptions
- `Example:` / `Examples:` — usage examples (doctest format)
- `Note:` / `Notes:` — important caveats
- `Attributes:` — class-level attributes (on the class docstring)
- `Todo:` — planned work

**NumPy style:**
```python
def calculate_distance(point_a, point_b):
    """Calculate the Euclidean distance between two 2D points.

    Parameters
    ----------
    point_a : tuple of float
        The first point as (x, y).
    point_b : tuple of float
        The second point as (x, y).

    Returns
    -------
    float
        The Euclidean distance between the two points.

    Raises
    ------
    ValueError
        If either point does not have exactly 2 coordinates.

    See Also
    --------
    manhattan_distance : Compute the L1 distance.

    Examples
    --------
    >>> calculate_distance((0, 0), (3, 4))
    5.0
    """
```

NumPy style sections:
- `Parameters` — input arguments
- `Returns` / `Yields` — output
- `Raises` — exceptions
- `See Also` — related functions
- `Notes` — mathematical or implementation notes
- `References` — citations
- `Examples` — doctest-format examples
- `Attributes` — class attributes
- `Warnings` — deprecation or usage warnings

**Sphinx/reST style:**
```python
def calculate_distance(point_a, point_b):
    """Calculate the Euclidean distance between two 2D points.

    :param point_a: The first point as (x, y).
    :type point_a: tuple[float, float]
    :param point_b: The second point as (x, y).
    :type point_b: tuple[float, float]
    :returns: The Euclidean distance between the two points.
    :rtype: float
    :raises ValueError: If either point does not have exactly 2 coordinates.

    .. note::
        Uses the standard Euclidean formula.

    .. code-block:: python

        >>> calculate_distance((0, 0), (3, 4))
        5.0
    """
```

**Detection heuristic:** Search existing docstrings for `Args:` → Google,
`Parameters\n----------` → NumPy, `:param` → Sphinx. Count occurrences
across the project; use whichever appears most. If tied or no existing
docstrings, default to Google style.

## Placement
Immediately after the `def` or `class` line, indented to match the function body.

## Python Edge Cases
- **Multi-line signatures**: Docstring goes on the line after the closing `):`
- **Dataclasses**: Document the class, not `__init__`. Use `Attributes:` section.
- **NamedTuples / TypedDicts**: Document at the class level.
- **Protocols (typing.Protocol)**: Document each abstract method.
- **Context managers**: Document `__enter__` return type and `__exit__` behavior.
- **Generators**: Use `Yields:` instead of `Returns:`.
- **Async generators**: Use `Yields:` and mention it's async.
- **Coroutines**: Document like normal functions; mention if the return is an awaitable.
- **`*args, **kwargs`**: Document the expected types/meanings if known.
  ```python
  def log(*messages: str, level: str = "INFO", **extra: Any) -> None:
      """Log one or more messages at the specified level.

      Args:
          *messages: One or more message strings to log.
          level: The log level. Defaults to "INFO".
          **extra: Additional key-value pairs added to the log record.
      """
  ```
- **Type aliases**: Add a module-level docstring comment or `#:` annotation.
- **Overloaded functions (`@overload`)**: Document only the implementation body, not the stubs.

```