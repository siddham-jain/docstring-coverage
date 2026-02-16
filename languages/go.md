# Go

## Detecting Definitions
```
^func\s+(\w+)\s*\(                            # package-level function
^func\s+(\w+)\s*\[[\w\s,~|]+\]\s*\(           # generic function (Go 1.18+)
^func\s+\((\w+)\s+\*?(\w+)\)\s+(\w+)\s*\(     # method with receiver
^type\s+(\w+)\s+struct                          # struct
^type\s+(\w+)\s+interface                       # interface
^type\s+(\w+)\s+\w+                             # type alias / named type
^type\s+(\w+)\s*\[[\w\s,~|]+\]\s+              # generic type (Go 1.18+)
^var\s+(\w+)\s+                                 # package-level var (document exported ones)
^const\s+(\w+)\s+                               # package-level const
```

## Docstring Format (Go doc comments)

**Function:**
```go
// CalculateDistance returns the Euclidean distance between two 2D points
// represented as float64 slices of length 2.
//
// It panics if either slice has fewer than 2 elements.
func CalculateDistance(pointA, pointB []float64) float64 {
```

**Struct:**
```go
// Point represents a 2D coordinate with X and Y components.
//
// A zero-value Point is the origin (0, 0).
type Point struct {
	// X is the horizontal coordinate.
	X float64
	// Y is the vertical coordinate.
	Y float64
}
```

**Interface:**
```go
// DistanceCalculator defines the contract for computing spatial distances.
//
// Implementations must be safe for concurrent use.
type DistanceCalculator interface {
	// Distance returns the distance between points a and b.
	Distance(a, b Point) float64
}
```

**Go doc conventions:**
- First line starts with the exported name.
- First sentence is a complete sentence ending with a period.
- Use `//` line comments, not `/* */` block comments.
- Blank `//` lines separate paragraphs.
- Use `//   ` (tab or 4 spaces) for pre-formatted text / code examples.
- Document unexported functions only if they are complex.
- Group related constants/vars with a single doc comment on the block.
  ```go
  // Standard distance metrics.
  const (
  	MetricEuclidean = "euclidean"
  	MetricManhattan = "manhattan"
  )
  ```
- Since Go 1.19, doc comments support links: `[CalculateDistance]`, headers: `# Section`, and lists.

## Placement
Immediately before the `func`, `type`, `var`, or `const` definition.
No blank line between comment and definition.

## Go Edge Cases
- **Methods with pointer receivers**: Document on the method, not the receiver type.
- **Exported vs unexported**: Always document exported symbols. Document unexported if non-trivial.
- **Error return values**: Describe the conditions that produce non-nil errors.
  ```go
  // ParseConfig reads and validates the configuration file at path.
  // It returns an error if the file cannot be read or contains invalid YAML.
  func ParseConfig(path string) (*Config, error) {
  ```
- **Functional options pattern**: Document the option constructor.
  ```go
  // WithTimeout sets the client timeout duration.
  // The default is 30 seconds.
  func WithTimeout(d time.Duration) Option {
  ```
- **init() functions**: Document with `// init ...` explaining the side effect.
- **Test functions**: No doc comments needed, but add a one-line `//` if the test name is unclear.
- **Generic types/functions (Go 1.18+)**: Describe type constraints in prose.
