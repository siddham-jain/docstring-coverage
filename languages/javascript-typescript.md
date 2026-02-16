# JavaScript / TypeScript

## Detecting Definitions
```
^(\s*)(export\s+)?(default\s+)?(async\s+)?function\s*\*?\s*(\w+)  # named function (incl. generators)
^(\s*)(export\s+)?(const|let|var)\s+(\w+)\s*=\s*(async\s+)?\(      # arrow function assigned to variable
^(\s*)(export\s+)?(const|let|var)\s+(\w+)\s*=\s*(async\s+)?function # function expression
^(\s*)(export\s+)?(default\s+)?(abstract\s+)?class\s+(\w+)         # class
^(\s+)(public|private|protected|static|readonly|async|\s)*(\w+)\s*\(  # class method
^(\s+)(get|set)\s+(\w+)\s*\(                                        # accessor
^(\s*)(export\s+)?(type|interface)\s+(\w+)                          # TS type/interface
^(\s*)(export\s+)?enum\s+(\w+)                                      # TS enum
```

## Docstring Format (JSDoc)

**JavaScript (full type annotations):**
```javascript
/**
 * Calculate the Euclidean distance between two 2D points.
 *
 * @param {[number, number]} pointA - The first point as [x, y].
 * @param {[number, number]} pointB - The second point as [x, y].
 * @returns {number} The Euclidean distance between the two points.
 * @throws {RangeError} If either point does not have exactly 2 coordinates.
 *
 * @example
 * calculateDistance([0, 0], [3, 4]); // => 5
 */
function calculateDistance(pointA, pointB) {
```

**TypeScript (types already in signature, omit JSDoc types):**
```typescript
/**
 * Calculate the Euclidean distance between two 2D points.
 *
 * @param pointA - The first point as [x, y].
 * @param pointB - The second point as [x, y].
 * @returns The Euclidean distance between the two points.
 * @throws {RangeError} If either point does not have exactly 2 coordinates.
 *
 * @example
 * calculateDistance([0, 0], [3, 4]); // => 5
 */
function calculateDistance(pointA: [number, number], pointB: [number, number]): number {
```

**Common JSDoc tags:**
- `@param` — parameters
- `@returns` — return value
- `@throws` / `@exception` — thrown errors
- `@example` — code example
- `@template` — generic type parameter (TS)
- `@deprecated` — deprecation notice
- `@see` — reference to related symbol
- `@since` — version introduced
- `@async` — mark as async (implicit in TS)
- `@typedef` / `@callback` — document complex types in JS
- `@property` / `@prop` — document object shape properties
- `@default` — default value

**React component documentation:**
```typescript
/**
 * Display a user's profile card with avatar and contact info.
 *
 * @param props - Component props.
 * @param props.user - The user object to display.
 * @param props.compact - Render in compact mode. Defaults to false.
 * @param props.onEdit - Callback fired when the edit button is clicked.
 *
 * @example
 * 
 */
export function UserCard({ user, compact = false, onEdit }: UserCardProps) {
```

**TypeScript interfaces and types:**
```typescript
/**
 * Configuration options for the HTTP client.
 *
 * @property baseUrl - The API base URL.
 * @property timeout - Request timeout in milliseconds. Defaults to 30000.
 * @property retries - Number of retry attempts on failure. Defaults to 3.
 * @property headers - Additional headers to include in every request.
 */
export interface HttpClientConfig {
  baseUrl: string;
  timeout?: number;
  retries?: number;
  headers?: Record;
}
```

## Placement
Immediately before the function/class/method/interface definition.

## JS/TS Edge Cases
- **Arrow functions**: Place JSDoc before the `const`/`let`/`var` declaration.
- **Default exports**: `/** ... */ export default function ...`
- **Object methods**: Place JSDoc before each method in an object literal.
- **Destructured params**: Document the overall shape, then individual properties with `@param props.name`.
- **Overloaded TS functions**: Document the implementation signature; mention overloads in description.
- **Generics**: Use `@template` in JS; in TS the generic is in the signature.
- **Getter/setter pairs**: Document the getter; skip the setter unless it has side effects.
- **Module-level constants**: Use `/** @const */` or a simple `/** description */`.
- **Callback parameters**: Use `@callback` in JS or describe inline.
- **Express/Koa route handlers**: Document the route, HTTP method, expected body/query, and response shape.
  ```javascript
  /**
   * Create a new user account.
   *
   * @route POST /api/users
   * @param {import('express').Request} req - Express request. Body: { email, password, name }.
   * @param {import('express').Response} res - Express response. Returns 201 with the created user.
   */
  router.post('/users', async (req, res) => {
  ```
