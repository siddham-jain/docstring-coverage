# C / C++

## Detecting Definitions
```
^(\w[\w\s\*&:<>,]+)\s+(\w+)\s*\(               # C/C++ function
^(\s*)(template\s*<[^>]+>\s*)?class\s+(\w+)     # C++ class (incl. template)
^(\s*)(template\s*<[^>]+>\s*)?struct\s+(\w+)    # struct (incl. template)
^(\s*)namespace\s+(\w+)                          # namespace
^(\s*)enum(\s+class)?\s+(\w+)                    # enum / enum class
^(\s*)(template\s*<[^>]+>\s*)?(\w+)\s+(\w+)\s*\(  # template function
^(\s*)typedef\s+                                 # typedef
^(\s*)using\s+(\w+)\s*=                          # type alias (C++11)
^(\s*)#define\s+(\w+)\(                          # function-like macro
```

## Docstring Format (Doxygen)

**Function:**
```c
/**
 * @brief Calculate the Euclidean distance between two 2D points.
 *
 * Uses the standard formula: sqrt((x2-x1)^2 + (y2-y1)^2).
 *
 * @param[in] point_a The first point as a 2-element array [x, y].
 * @param[in] point_b The second point as a 2-element array [x, y].
 * @return The Euclidean distance between the two points.
 *
 * @note Both arrays must have at least 2 elements. Behavior is
 *       undefined otherwise.
 *
 * @code
 * double a[] = {0.0, 0.0};
 * double b[] = {3.0, 4.0};
 * double d = calculate_distance(a, b); // d == 5.0
 * @endcode
 *
 * @see manhattan_distance
 * @since 1.2.0
 */
double calculate_distance(const double point_a[2], const double point_b[2]);
```

**Class:**
```cpp
/**
 * @brief A 2D point with distance computation capabilities.
 *
 * @tparam T The numeric type for coordinates. Must be arithmetic.
 *
 * Thread-safe for const operations.
 */
template 
class Point {
public:
    /**
     * @brief Construct a point at the given coordinates.
     *
     * @param x The horizontal coordinate.
     * @param y The vertical coordinate.
     */
    Point(T x, T y);

    /**
     * @brief Compute the distance to another point.
     *
     * @param other The target point.
     * @return The Euclidean distance to @p other.
     */
    double distanceTo(const Point& other) const;
};
```

**Common Doxygen tags:**
- `@brief` — one-line summary
- `@param[in]`, `@param[out]`, `@param[in,out]` — parameters with direction
- `@return` / `@returns` — return value
- `@throws` / `@throw` — exceptions (C++)
- `@tparam` — template parameter
- `@pre` — preconditions
- `@post` — postconditions
- `@invariant` — class invariant
- `@note` — important note
- `@warning` — warnings
- `@deprecated` — deprecation
- `@see` — cross-reference
- `@since` — version introduced
- `@code` / `@endcode` — code example block
- `@retval` — specific return values
  ```c
  /**
   * @retval 0 Success.
   * @retval -1 The input was invalid.
   * @retval -2 Memory allocation failed.
   */
  ```
- `@file` — file-level documentation (at top of file)
- `@defgroup` / `@ingroup` — grouping related functions

## Placement
Immediately before the function/class/struct definition or declaration.

## C/C++ Edge Cases
- **Header vs source**: Document in the header (.h/.hpp) declaration, not the source definition.
- **`static` functions**: Document even if file-scoped; they serve internal APIs.
- **Macros**: Use `@def` and document parameters.
  ```c
  /**
   * @def MAX(a, b)
   * @brief Return the larger of two values.
   * @param a First value.
   * @param b Second value.
   */
  #define MAX(a, b) ((a) > (b) ? (a) : (b))
  ```
- **Operator overloads**: Document the semantics, e.g., "Compare two points for equality."
- **Move/copy constructors**: Document ownership transfer semantics.
- **RAII classes**: Document resource acquisition in constructor, release in destructor.
- **Template specializations**: Document differences from the primary template.
- **`constexpr` functions**: Document compile-time usage.
- **Concepts (C++20)**: Document with `///` before the concept.
- **Coroutines (C++20)**: Document the awaitable return type and co_yield/co_return semantics.

---

# C#

## Detecting Definitions
```
^(\s*)(public|private|protected|internal|static|virtual|override|abstract|sealed|async|partial|\s)+\s+[\w<>\[\],\s]+\s+(\w+)\s*\(  # method
^(\s*)(public|private|protected|internal|static|abstract|sealed|partial|\s)*class\s+(\w+)       # class
^(\s*)(public|private|protected|internal|\s)*interface\s+(\w+)                                   # interface
^(\s*)(public|private|protected|internal|\s)*struct\s+(\w+)                                      # struct
^(\s*)(public|private|protected|internal|\s)*enum\s+(\w+)                                        # enum
^(\s*)(public|private|protected|internal|\s)*record\s+(\w+)                                      # record
^(\s*)(public|private|protected|internal|\s)*delegate\s+                                         # delegate
```

## Docstring Format (XML doc comments)

**Method:**
```csharp
/// 
/// Calculate the Euclidean distance between two 2D points.
/// 
/// The first point as (x, y).
/// The second point as (x, y).
/// The Euclidean distance between the two points.
/// 
/// Thrown when either point has invalid coordinates.
/// 
/// 
/// 
/// var dist = CalculateDistance((0, 0), (3, 4)); // 5.0
/// 
/// 
/// 
public double CalculateDistance((double X, double Y) pointA, (double X, double Y) pointB)
{
```

**Class:**
```csharp
/// 
/// Represents a 2D point with distance computation capabilities.
/// 
/// The numeric type for coordinates.
/// 
/// This class is immutable and thread-safe.
/// 
public class Point where T : struct, INumber
{
```

**Common XML doc tags:**
- `<summary>` — brief description (required)
- `<param name="x">` — parameter
- `<typeparam name="T">` — generic type parameter
- `<returns>` — return value
- `<exception cref="Type">` — thrown exceptions
- `<remarks>` — additional details
- `<example>` + `<code>` — code example
- `<value>` — property value description
- `<seealso cref=""/>` — cross-reference
- `<inheritdoc/>` — inherit parent doc
- `<see cref=""/>` — inline reference

## Placement
Immediately before the definition using `///` XML doc comments.

## C# Edge Cases
- **Properties**: Use `<value>` tag.
  ```csharp
  /// <summary>
  /// Gets the horizontal coordinate.
  /// </summary>
  /// <value>The X component of the point.</value>
  public double X { get; }
  ```
- **Async methods**: Document the return type as the unwrapped value, not `Task<T>`.
- **Extension methods**: Note that it extends the target type.
- **Records**: Document the record; primary constructor params become properties.
- **Pattern matching methods**: Describe each pattern branch if complex.
- **Events**: Document when the event is raised.
- **Indexers**: Use `<param name="index">`.
- **Nullable reference types**: Mention when null is a valid return/parameter.
