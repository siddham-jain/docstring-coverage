# Rust

## Detecting Definitions
```
^(\s*)(pub(\((crate|super|in\s+\w+(::\w+)*)\))?\s+)?(async\s+)?(unsafe\s+)?fn\s+(\w+)  # function
^(\s*)(pub(\((crate|super)\))?\s+)?struct\s+(\w+)                      # struct
^(\s*)(pub(\((crate|super)\))?\s+)?enum\s+(\w+)                        # enum
^(\s*)(pub(\((crate|super)\))?\s+)?trait\s+(\w+)                       # trait
^(\s*)(pub(\((crate|super)\))?\s+)?type\s+(\w+)                        # type alias
^(\s*)impl(<[\w\s,:'<>+]+>)?\s+(\w+)                                   # impl block
^(\s*)(pub(\((crate|super)\))?\s+)?macro_rules!\s+(\w+)                # macro
^(\s*)(pub(\((crate|super)\))?\s+)?mod\s+(\w+)                         # module
```

## Docstring Format (rustdoc)

**Function:**
```rust
/// Calculate the Euclidean distance between two 2D points.
///
/// # Arguments
///
/// * `point_a` - The first point as (x, y).
/// * `point_b` - The second point as (x, y).
///
/// # Returns
///
/// The Euclidean distance between the two points.
///
/// # Panics
///
/// Panics if called with NaN coordinates (debug builds only).
///
/// # Examples
///
/// ```
/// use mylib::calculate_distance;
///
/// let dist = calculate_distance((0.0, 0.0), (3.0, 4.0));
/// assert!((dist - 5.0).abs() < f64::EPSILON);
/// ```
pub fn calculate_distance(point_a: (f64, f64), point_b: (f64, f64)) -> f64 {
```

**Struct with fields:**
```rust
/// A 2D point with floating-point coordinates.
///
/// # Examples
///
/// ```
/// let origin = Point { x: 0.0, y: 0.0 };
/// ```
pub struct Point {
    /// The horizontal coordinate.
    pub x: f64,
    /// The vertical coordinate.
    pub y: f64,
}
```

**Enum:**
```rust
/// Supported distance metrics for spatial calculations.
pub enum DistanceMetric {
    /// Standard Euclidean (L2) distance.
    Euclidean,
    /// Manhattan (L1 / taxicab) distance.
    Manhattan,
    /// Chebyshev (L-infinity) distance.
    Chebyshev,
}
```

**Trait:**
```rust
/// A trait for types that can compute distances between points.
///
/// # Safety
///
/// Implementations must return non-negative finite values for all valid inputs.
pub trait Distance {
    /// Compute the distance between `a` and `b`.
    fn distance(&self, a: (f64, f64), b: (f64, f64)) -> f64;
}
```

**Rustdoc sections:**
- `# Arguments` — function parameters
- `# Returns` — return value
- `# Errors` — when `Result::Err` is returned
- `# Panics` — when the function panics
- `# Safety` — for `unsafe` functions, describe invariants the caller must uphold
- `# Examples` — runnable doc-tests (```rust blocks)

## Placement
Immediately before the definition using `///` doc comments.
Use `//!` for module-level and crate-level documentation (at the top of `lib.rs` or `mod.rs`).

## Rust Edge Cases
- **`unsafe fn`**: Always include a `# Safety` section listing caller invariants.
- **`Result` return**: Include `# Errors` section describing each error variant.
- **`impl` blocks**: Document the impl block if it adds behaviour; document individual methods too.
- **Trait implementations**: Use `/// See [`TraitName::method`].` or provide impl-specific notes.
- **Macros (`macro_rules!`)**: Document with `///` before the macro. Show expansion examples.
- **Feature-gated items**: Mention the required feature flag.
  ```rust
  /// Serialize the point to JSON.
  ///
  /// Requires the `serde` feature.
  #[cfg(feature = "serde")]
  pub fn to_json(&self) -> String {
  ```
- **Derive macros**: No doc needed on the derive, but document the struct.
- **Async functions**: Document like sync; mention if the future is `Send`.
- **Closures as params**: Describe expected closure signature and semantics in the `# Arguments` section.
- **Associated types and constants in traits**: Document each with `///`.
