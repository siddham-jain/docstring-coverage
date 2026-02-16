# Swift

## Detecting Definitions
```
^(\s*)(public|private|fileprivate|internal|open|static|class|final|override|mutating|nonmutating|\s)*func\s+(\w+)  # function/method
^(\s*)(public|private|fileprivate|internal|open|final|\s)*(class|struct|actor)\s+(\w+)   # class/struct/actor
^(\s*)(public|private|fileprivate|internal|\s)*protocol\s+(\w+)            # protocol
^(\s*)(public|private|fileprivate|internal|\s)*enum\s+(\w+)                # enum
^(\s*)(public|private|fileprivate|internal|\s)*typealias\s+(\w+)           # typealias
^(\s*)(public|private|fileprivate|internal|\s)*extension\s+(\w+)           # extension
```

## Docstring Format (Swift doc comments)

**Function:**
```swift
/// Calculate the Euclidean distance between two 2D points.
///
/// Uses the standard formula: `sqrt((x2-x1)^2 + (y2-y1)^2)`.
///
/// - Parameters:
///   - pointA: The first point as (x, y).
///   - pointB: The second point as (x, y).
/// - Returns: The Euclidean distance between the two points.
/// - Throws: `InvalidCoordinateError` if coordinates contain NaN.
///
/// - Complexity: O(1)
///
/// ```swift
/// let dist = calculateDistance(pointA: (0, 0), pointB: (3, 4)) // 5.0
/// ```
///
/// - SeeAlso: `manhattanDistance(_:_:)`
func calculateDistance(pointA: (Double, Double), pointB: (Double, Double)) throws -> Double {
```

**Struct:**
```swift
/// A 2D point with floating-point coordinates.
///
/// `Point` is a value type suitable for use in collections and as
/// dictionary keys (conforms to `Hashable`).
///
/// ```swift
/// let origin = Point(x: 0, y: 0)
/// ```
struct Point: Hashable {
    /// The horizontal coordinate.
    let x: Double
    /// The vertical coordinate.
    let y: Double
}
```

**Swift doc comment callouts:**
- `- Parameters:` (multi-param) or `- Parameter name:` (single param)
- `- Returns:` — return value
- `- Throws:` — thrown errors
- `- Complexity:` — Big-O complexity
- `- Note:` / `- Important:` / `- Warning:` — callout boxes
- `- Precondition:` / `- Postcondition:` — contracts
- `- SeeAlso:` — cross-reference
- `- Since:` — version
- `- Tag:` — arbitrary tag
- Use backticks for inline code references to other symbols.

## Placement
Immediately before the definition using `///` doc comments.

## Swift Edge Cases
- **Closures as params**: Describe expected closure signature.
- **`@MainActor` / actors**: Mention concurrency isolation.
- **`async throws`**: Document both the async nature and error conditions.
- **Protocol extensions with default implementations**: Document on the protocol requirement.
- **Property wrappers** (`@Published`, `@State`, `@Binding`): Document the wrapped value.
- **Result builders**: Document the DSL syntax.
- **Subscripts**: Document like functions.
