# PHP

## Detecting Definitions
```
^(\s*)(public|private|protected|static|abstract|final|\s)*function\s+(\w+)\s*\(  # function/method
^(\s*)(abstract|final|\s)*class\s+(\w+)                                           # class
^(\s*)interface\s+(\w+)                                                            # interface
^(\s*)trait\s+(\w+)                                                                # trait
^(\s*)enum\s+(\w+)                                                                 # enum (PHP 8.1+)
```

## Docstring Format (PHPDoc)

```php
/**
 * Calculate the Euclidean distance between two 2D points.
 *
 * @param  array{0: float, 1: float}  $pointA  The first point as [x, y].
 * @param  array{0: float, 1: float}  $pointB  The second point as [x, y].
 * @return float The Euclidean distance between the two points.
 *
 * @throws \InvalidArgumentException If either point does not have exactly 2 elements.
 *
 * @since 1.2.0
 * @see   self::manhattanDistance()
 */
public function calculateDistance(array $pointA, array $pointB): float
{
```

**Common PHPDoc tags:**
- `@param Type $name description` — parameter
- `@return Type description` — return value
- `@throws ExceptionClass description` — exception
- `@var Type` — property/variable type
- `@property Type $name` — magic property
- `@method ReturnType methodName(params)` — magic method
- `@template T` — generic type (PHPStan/Psalm)
- `@extends`, `@implements` — generic parent types
- `@deprecated` — deprecation
- `@see` — cross-reference
- `@since` — version
- `@author` — only if project convention requires it
- `@phpstan-param`, `@phpstan-return` — PHPStan-specific refined types
- `@psalm-param`, `@psalm-return` — Psalm-specific refined types

## Placement
Immediately before the function/class/method definition.

## PHP Edge Cases
- **Constructor property promotion** (PHP 8.0+): Document promoted params in the constructor doc.
- **Named arguments**: Describe each by name.
- **Union types**: `@param int|string $id`.
- **Intersection types** (PHP 8.1+): `@param Countable&Traversable $collection`.
- **Enums** (PHP 8.1+): Document each case.
- **Fibers**: Document the expected yield/resume protocol.
- **Magic methods (`__get`, `__call`)**: Use `@property` and `@method` on the class.
- **Closures / callables**: Describe expected signature with `@param callable(int): string $formatter`.
