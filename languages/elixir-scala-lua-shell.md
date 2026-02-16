# Scala

## Detecting Definitions
```
^(\s*)(def)\s+(\w+)                               # method
^(\s*)(class|case\s+class|abstract\s+class)\s+(\w+)  # class
^(\s*)(trait)\s+(\w+)                              # trait
^(\s*)(object)\s+(\w+)                             # object
^(\s*)(enum)\s+(\w+)                               # enum (Scala 3)
^(\s*)(type)\s+(\w+)                               # type alias
^(\s*)(val|var|lazy\s+val)\s+(\w+)                 # value definitions
^(\s*)(given)\s+(\w+)                              # given instance (Scala 3)
^(\s*)(extension)\s*\(                             # extension method (Scala 3)
```

## Docstring Format (Scaladoc)

```scala
/** Calculate the Euclidean distance between two 2D points.
 *
 * Uses the standard formula: `sqrt((x2-x1)^2 + (y2-y1)^2)`.
 *
 * @param pointA The first point as (x, y).
 * @param pointB The second point as (x, y).
 * @return The Euclidean distance between the two points.
 * @throws IllegalArgumentException if coordinates contain NaN.
 *
 * @example {{{
 *   calculateDistance((0.0, 0.0), (3.0, 4.0))  // 5.0
 * }}}
 *
 * @see [[manhattanDistance]]
 * @since 1.2.0
 */
def calculateDistance(pointA: (Double, Double), pointB: (Double, Double)): Double = {
```

**Common Scaladoc tags:**
- `@param` — parameter
- `@tparam` — type parameter
- `@return` — return value
- `@throws` — exception
- `@see` — cross-reference (use `[[ClassName.method]]`)
- `@note` — important note
- `@example` — usage example (use `{{{ }}}` for code blocks)
- `@since` — version
- `@deprecated` — deprecation
- `@constructor` — primary constructor docs
- `@group` / `@groupname` — grouping

## Placement
Immediately before the definition.

## Scala Edge Cases
- **Case classes**: Document primary constructor params; they're public vals.
- **Implicit parameters / using clauses (Scala 3)**: Document their purpose.
- **Extension methods (Scala 3)**: Document the extended type.
- **Given instances (Scala 3)**: Document what they provide and when resolved.
- **Pattern matching in function params**: Document the expected shapes.
- **By-name parameters (`:=> T`)**: Mention lazy evaluation.
- **Companion objects**: Document factory methods and implicit conversions.

---

# Elixir

## Detecting Definitions
```
^(\s*)def\s+(\w+[\?!]?)                  # public function
^(\s*)defp\s+(\w+[\?!]?)                 # private function
^(\s*)defmodule\s+(\w+)                  # module
^(\s*)defmacro\s+(\w+)                   # macro
^(\s*)defprotocol\s+(\w+)               # protocol
^(\s*)defimpl\s+(\w+)                    # protocol implementation
^(\s*)defstruct                           # struct definition
^(\s*)@callback\s+(\w+)                  # behaviour callback
```

## Docstring Format (@doc / @moduledoc)

**Function:**
```elixir
@doc """
Calculate the Euclidean distance between two 2D points.

## Parameters

  * `point_a` - The first point as `{x, y}`.
  * `point_b` - The second point as `{x, y}`.

## Returns

The Euclidean distance as a float.

## Examples

    iex> MyModule.calculate_distance({0, 0}, {3, 4})
    5.0

"""
@spec calculate_distance({number, number}, {number, number}) :: float
def calculate_distance(point_a, point_b) do
```

**Module:**
```elixir
@moduledoc """
Provides spatial distance computation utilities.

This module implements various distance metrics for 2D coordinate pairs.

## Usage

    alias MyApp.Distance

    Distance.euclidean({0, 0}, {3, 4})
    Distance.manhattan({0, 0}, {3, 4})
"""
defmodule MyApp.Distance do
```

**Elixir conventions:**
- Use `@doc` for function docs, `@moduledoc` for module docs.
- Use `@doc false` to hide from documentation.
- `@spec` (typespec) goes between `@doc` and `def`.
- Use `@typedoc` for custom types.
- `iex>` prefix for doctest examples (these are runnable).
- Use `@callback` docs in behaviours.
- Private functions (`defp`) don't support `@doc`.

## Placement
`@doc` attribute immediately before `@spec` (if present) or `def`.

## Elixir Edge Cases
- **Multi-clause functions**: Document on the first clause only.
- **Guards**: Mention guard constraints in the description.
- **Pipe-friendly functions**: Note that the function is designed for piping (subject as first arg).
- **GenServer callbacks**: Document the expected message format and return.
- **Phoenix controllers**: Document the expected conn params and response.
- **Macros**: Document what the macro generates, not the macro internals.

---

# Lua

## Detecting Definitions
```
^(\s*)(local\s+)?function\s+[\w.:]+\s*\(       # named function
^(\s*)(local\s+)?(\w+)\s*=\s*function\s*\(      # function assigned to variable
^(\s*)(\w+)\.(\w+)\s*=\s*function\s*\(           # method on table
```

## Docstring Format (LDoc / EmmyLua)

**LDoc style:**
```lua
--- Calculate the Euclidean distance between two 2D points.
-- Uses the standard Euclidean formula.
-- @param point_a table The first point as {x, y}.
-- @param point_b table The second point as {x, y}.
-- @return number The Euclidean distance.
-- @raise error if either point is nil.
-- @usage
-- local d = calculate_distance({0, 0}, {3, 4})  -- 5.0
function calculate_distance(point_a, point_b)
```

**EmmyLua style (common in Neovim/LSP projects):**
```lua
---Calculate the Euclidean distance between two 2D points.
---@param point_a {x: number, y: number} The first point.
---@param point_b {x: number, y: number} The second point.
---@return number distance The Euclidean distance.
function calculate_distance(point_a, point_b)
```

**Detection heuristic:** Look for `---@param` (EmmyLua) vs `-- @param` (LDoc).
EmmyLua is more common in modern projects. Default to EmmyLua.

## Placement
Immediately before the function definition.

## Lua Edge Cases
- **Colon methods** (`function obj:method()`): The `self` parameter is implicit; don't document it.
- **Metatables**: Document `__index`, `__newindex`, `__call` etc. on the metatable.
- **Module tables**: Document the module-level table with `---@class`.
- **Varargs (`...`)**: Describe expected arguments.

---

# Shell / Bash

## Detecting Definitions
```
^(\w+)\s*\(\)                      # function_name()
^function\s+(\w+)                  # function keyword style
```

## Docstring Format

There is no standard, but two common conventions:

**Header block style:**
```bash
# Calculate the Euclidean distance between two 2D points.
#
# Arguments:
#   $1 - x1 coordinate
#   $2 - y1 coordinate
#   $3 - x2 coordinate
#   $4 - y2 coordinate
#
# Outputs:
#   Writes the distance to stdout.
#
# Returns:
#   0 on success, 1 if arguments are missing.
calculate_distance() {
```

**Google Shell Style Guide format:**
```bash
#######################################
# Calculate the Euclidean distance between two 2D points.
# Globals:
#   None
# Arguments:
#   x1, y1, x2, y2 — point coordinates
# Outputs:
#   Writes distance to stdout
# Returns:
#   0 if successful, non-zero on error
#######################################
calculate_distance() {
```

**Detection heuristic:** Look for `#######################################` lines (Google style)
or simple `# Arguments:` blocks. Default to the simpler header block style.

## Placement
Immediately before the function definition.

## Shell Edge Cases
- **Sourced scripts**: Document functions that are exported or sourced.
- **Main function pattern**: Document the `main()` function with script-level usage.
- **Globals**: List read/modified global variables.
- **Subshell functions**: Note if the function runs in a subshell.
- **Pipefail / errexit**: Mention if the function depends on shell options.
