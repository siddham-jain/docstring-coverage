# Java

## Detecting Definitions
```
^(\s*)(public|private|protected|static|final|abstract|synchronized|native|default|\s)+\s+(<[\w\s,<>?]+>\s+)?\w[\w<>\[\],\s]*\s+(\w+)\s*\(  # method (incl. generics)
^(\s*)(@\w+\s+)*(public|private|protected|static|final|abstract|\s)*class\s+(\w+)     # class
^(\s*)(@\w+\s+)*(public|private|protected|static|final|abstract|\s)*interface\s+(\w+) # interface
^(\s*)(@\w+\s+)*(public|private|protected|static|final|abstract|\s)*enum\s+(\w+)      # enum
^(\s*)(@\w+\s+)*(public|private|protected|static|final|abstract|\s)*record\s+(\w+)    # record (Java 16+)
^(\s*)(@\w+\s+)*(public|private|protected|static|final|abstract|\s)*@interface\s+(\w+) # annotation type
```

## Docstring Format (Javadoc)

**Method:**
```java
/**
 * Calculate the Euclidean distance between two 2D points.
 *
 * Uses the standard formula: sqrt((x2-x1)^2 + (y2-y1)^2).
 *
 * @param pointA the first point as a double array [x, y]
 * @param pointB the second point as a double array [x, y]
 * @return the Euclidean distance between the two points
 * @throws IllegalArgumentException if either point does not have exactly 2 coordinates
 * @since 1.2.0
 * @see #manhattanDistance(double[], double[])
 */
public double calculateDistance(double[] pointA, double[] pointB) {
```

**Class:**
```java
/**
 * An immutable 2D point with distance computation capabilities.
 *
 * Thread-safe. Instances are created via the factory method {@link #of(double, double)}.
 *
 * @param  the numeric type for coordinates
 * @author Jane Doe
 * @since 1.0.0
 */
public class Point {
```

**Enum:**
```java
/**
 * Supported distance metrics for spatial calculations.
 *
 * Each constant provides a {@link #compute(double[], double[])} method.
 */
public enum DistanceMetric {
    /** Standard Euclidean (L2) distance. */
    EUCLIDEAN,
    /** Manhattan (L1) distance. */
    MANHATTAN,
    /** Chebyshev (L-infinity) distance. */
    CHEBYSHEV;
```

**Common Javadoc tags:**
- `@param` — parameters (including type parameters like `@param <T>`)
- `@return` — return value
- `@throws` / `@exception` — thrown exceptions
- `@see` — cross-reference
- `@since` — version introduced
- `@deprecated` — deprecation (pair with `@Deprecated` annotation)
- `@author` — only if project convention requires it
- `@serial` / `@serialField` — serialization docs
- `{@link ClassName#method}` — inline link
- `{@code expression}` — inline code
- `{@inheritDoc}` — inherit parent doc

## Placement
Immediately before the definition. After annotations if the project places
annotations on separate lines (which is the common convention).

## Java Edge Cases
- **Annotations on separate lines**: Javadoc goes before annotations.
  ```java
  /**
   * Handle incoming POST requests for user creation.
   */
  @PostMapping("/users")
  @ResponseStatus(HttpStatus.CREATED)
  public UserDto createUser(@Valid @RequestBody CreateUserRequest request) {
  ```
- **Generic methods**: Document type parameters with `@param <T>`.
- **Varargs**: Document as the logical collection, e.g., `@param values the values to process`.
- **Records**: Document the record class; parameters map to components.
- **Default interface methods**: Document like regular methods.
- **Lambda-heavy code**: Document the method accepting the lambda; describe the expected functional interface contract.
- **Builder pattern**: Document the `build()` method with all required/optional fields.
- **Enum constants**: Each constant gets its own `/** */` single-line Javadoc.

---

# Kotlin

## Detecting Definitions
```
^(\s*)(public|private|protected|internal|open|abstract|override|suspend|inline|infix|operator|tailrec|\s)*fun\s+(<[\w\s,:<>?*]+>\s+)?(\w+)  # function
^(\s*)(public|private|protected|internal|open|abstract|sealed|data|inner|value|annotation|\s)*class\s+(\w+)     # class
^(\s*)(public|private|protected|internal|\s)*interface\s+(\w+)           # interface
^(\s*)(public|private|protected|internal|\s)*object\s+(\w+)             # object
^(\s*)(public|private|protected|internal|\s)*enum\s+class\s+(\w+)      # enum class
^(\s*)(public|private|protected|internal|\s)*typealias\s+(\w+)         # typealias
```

## Docstring Format (KDoc)

**Function:**
```kotlin
/**
 * Calculate the Euclidean distance between two 2D points.
 *
 * Uses the standard formula: sqrt((x2-x1)^2 + (y2-y1)^2).
 *
 * @param pointA The first point as a [Pair] of (x, y).
 * @param pointB The second point as a [Pair] of (x, y).
 * @return The Euclidean distance between the two points.
 * @throws IllegalArgumentException if coordinates are NaN.
 * @sample com.example.Samples.distanceExample
 * @since 1.2.0
 * @see manhattanDistance
 */
fun calculateDistance(pointA: Pair, pointB: Pair): Double {
```

**Data class:**
```kotlin
/**
 * A 2D point with floating-point coordinates.
 *
 * @property x The horizontal coordinate.
 * @property y The vertical coordinate.
 * @constructor Create a point at the given coordinates.
 */
data class Point(val x: Double, val y: Double)
```

**Common KDoc tags:**
- `@param` — parameter
- `@return` — return value
- `@throws` / `@exception` — exception
- `@property` — class property
- `@constructor` — primary constructor
- `@receiver` — extension function receiver
- `@sample` — reference to a sample function
- `@see` — cross-reference
- `@since` — version
- `@suppress` — suppress warnings
- `[ClassName]` — inline link (KDoc uses square brackets, not `{@link}`)

## Placement
Immediately before the definition.

## Kotlin Edge Cases
- **Extension functions**: Use `@receiver` to document the receiver type.
- **Suspend functions**: Mention coroutine context requirements if any.
- **Inline functions / reified types**: Document type parameter constraints.
- **DSL builders**: Document the builder lambda and available methods.
- **Sealed classes/interfaces**: Document each subclass.
- **Companion object functions**: Document like regular functions.
- **Property delegates** (`by lazy`, `by Delegates.observable`): Document the delegated behavior.
- **Default parameter values**: Mention defaults in `@param` description.
- **Destructuring declarations**: Document component functions only if custom.
