# Ruby

## Detecting Definitions
```
^(\s*)def\s+(self\.)?(\w+[\?!=]?)       # method (incl. class methods and ? ! = suffixes)
^(\s*)class\s+(\w+)                      # class
^(\s*)module\s+(\w+)                     # module
^(\s*)attr_(reader|writer|accessor)\s+   # attribute declarations
```

## Docstring Format (YARD)

**Method:**
```ruby
# Calculate the Euclidean distance between two 2D points.
#
# @param point_a [Array] The first point as [x, y].
# @param point_b [Array] The second point as [x, y].
# @return [Float] The Euclidean distance between the two points.
# @raise [ArgumentError] If either point does not have exactly 2 coordinates.
#
# @example
#   calculate_distance([0, 0], [3, 4])  #=> 5.0
#
# @since 1.2.0
# @see #manhattan_distance
def calculate_distance(point_a, point_b)
```

**Class:**
```ruby
# Represents a 2D point with distance computation capabilities.
#
# @example
#   point = Point.new(3.0, 4.0)
#   point.distance_to(Point::ORIGIN)  #=> 5.0
#
# @attr_reader x [Float] The horizontal coordinate.
# @attr_reader y [Float] The vertical coordinate.
#
# @since 1.0.0
class Point
```

**Common YARD tags:**
- `@param name [Type] description` — parameter
- `@return [Type] description` — return value
- `@raise [ExceptionClass] description` — exception
- `@yield [Type] description` — block parameter
- `@yieldparam name [Type] description` — individual block params
- `@yieldreturn [Type] description` — block return
- `@example` — usage example
- `@option name [Type] :key description` — options hash keys
- `@overload method_name(params)` — document method overloads
- `@see` — cross-reference
- `@since` — version
- `@deprecated` — deprecation
- `@abstract` — abstract method
- `@api private` — mark as internal
- `@note` — important note
- `@todo` — planned work
- `@attr_reader` / `@attr_writer` / `@attr_accessor` — attribute docs

## Placement
Immediately before the `def`, `class`, or `module` line.

## Ruby Edge Cases
- **`self.method`** (class methods): Document just like instance methods.
- **`?` methods**: Describe boolean condition. `@return [Boolean]`.
- **`!` methods**: Describe the mutation or dangerous behavior.
- **`=` methods** (setters): Document value expectations and side effects.
- **`attr_accessor` / `attr_reader`**: Document with `@!attribute` or a comment block before the declaration.
- **Blocks and procs**: Use `@yield` and `@yieldparam`.
  ```ruby
  # Iterate over each point in the collection.
  #
  # @yield [point] Gives each point to the block.
  # @yieldparam point [Point] A point in the collection.
  # @return [Enumerator] if no block is given.
  def each(&block)
  ```
- **Keyword arguments**: Document each keyword param.
  ```ruby
  # @param name [String] The user name.
  # @param role [Symbol] The user role. Defaults to :viewer.
  # @option opts [Integer] :timeout Connection timeout in seconds.
  def create_user(name, role: :viewer, **opts)
  ```
- **method_missing / respond_to_missing?**: Document the dynamic interface.
- **DSL methods** (e.g., Rails `belongs_to`): Typically skip; document the resulting behavior on the class.
- **Modules used as mixins**: Document `included` / `extended` callbacks if complex.
