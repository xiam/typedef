# Typedef Specification

**typedef is a library that defines portable data shapes.**

## Core Concept

A *shape* describes what data looks like: its structure, constraints, and
semantics. Shapes are independent of any particular programming language,
serialization format, or runtime.

## Package Structure

```
typedef/             # Core: Schema struct, type constants
typedef/build/       # Fluent builder API
```

---

## `typedef/`

The core package. Contains only the `Schema` struct and type constants.

```go
import "github.com/xiam/typedef"
```

### Schema

A schema is a plain struct describing a shape:

```go
type Schema struct {
    // Type
    Type string `json:"type,omitempty"`

    // Object
    Properties           map[string]*Schema `json:"properties,omitempty"`
    AdditionalProperties *Schema            `json:"additionalProperties,omitempty"`
    Required             []string           `json:"required,omitempty"`

    // Array
    Items       *Schema `json:"items,omitempty"`
    UniqueItems bool    `json:"uniqueItems,omitempty"`

    // Numeric constraints
    Minimum          *float64 `json:"minimum,omitempty"`
    Maximum          *float64 `json:"maximum,omitempty"`
    ExclusiveMinimum *float64 `json:"exclusiveMinimum,omitempty"`
    ExclusiveMaximum *float64 `json:"exclusiveMaximum,omitempty"`
    MultipleOf       *float64 `json:"multipleOf,omitempty"`

    // String constraints
    MinLength *int   `json:"minLength,omitempty"`
    MaxLength *int   `json:"maxLength,omitempty"`
    Format    string `json:"format,omitempty"`

    // Array constraints
    MinItems *int `json:"minItems,omitempty"`
    MaxItems *int `json:"maxItems,omitempty"`

    // Enumeration
    Enum  []any `json:"enum,omitempty"`
    Const any   `json:"const,omitempty"`

    // Composition
    OneOf []*Schema `json:"oneOf,omitempty"`
    AnyOf []*Schema `json:"anyOf,omitempty"`
    AllOf []*Schema `json:"allOf,omitempty"`
    Not   *Schema   `json:"not,omitempty"`

    // References
    Ref  string             `json:"$ref,omitempty"`
    Defs map[string]*Schema `json:"$defs,omitempty"`

    // Metadata
    Title       string `json:"title,omitempty"`
    Description string `json:"description,omitempty"`
    Default     any    `json:"default,omitempty"`
    Examples    []any  `json:"examples,omitempty"`
    Nullable    bool   `json:"nullable,omitempty"`

    // Discriminator (for unions)
    Discriminator string `json:"discriminator,omitempty"`
}
```

### Type Constants

```go
const (
    TypeString  = "string"
    TypeNumber  = "number"
    TypeInteger = "integer"
    TypeBoolean = "boolean"
    TypeArray   = "array"
    TypeObject  = "object"
    TypeNull    = "null"
)
```

### Usage

Schemas can be created directly:

```go
// A string schema
s := &typedef.Schema{Type: typedef.TypeString}

// An object with properties
s := &typedef.Schema{
    Type: typedef.TypeObject,
    Properties: map[string]*typedef.Schema{
        "name":  {Type: typedef.TypeString},
        "age":   {Type: typedef.TypeInteger},
    },
    Required: []string{"name"},
}
```

For complex schemas, use the builder.

---

## `typedef/build/`

Fluent API for constructing schemas. Go-specific convenience.

```go
import "github.com/xiam/typedef/build"
```

### Primitives

```go
build.String()    // type: string
build.Number()    // type: number
build.Integer()   // type: integer
build.Boolean()   // type: boolean
build.Null()      // type: null
build.Any()       // {} (empty schema, matches anything)
```

### Objects

```go
// Basic object
build.Object().
    Prop("name", build.String()).
    Prop("age", build.Integer()).
    Schema()

// With required fields
build.Object().
    Prop("id", build.String()).
    Prop("name", build.String()).
    Required("id", "name").
    Schema()

// With optional additional properties
build.Object().
    Prop("id", build.String()).
    AdditionalProperties(build.String()).
    Schema()
```

### Maps

Maps are objects with uniform value types and no fixed properties:

```go
// map[string]string
build.Map(build.String())

// map[string]int with required keys
build.Map(build.Integer()).Required("count", "total")
```

### Arrays

```go
// Basic array
build.Array().Items(build.String()).Schema()

// With length constraints
build.Array().
    Items(build.Integer()).
    MinItems(1).
    MaxItems(10).
    Schema()
```

### Sets

Arrays with unique items:

```go
// Set of strings
build.Set(build.String())

// Set of integers
build.Set(build.Integer())
```

### Tuples

Fixed-length arrays with positional types:

```go
// [string, number, boolean]
build.Tuple(
    build.String(),
    build.Number(),
    build.Boolean(),
)
```

### String Constraints

```go
build.String().MinLength(1)              // non-empty
build.String().MaxLength(255)            // bounded
build.String().MinLength(1).MaxLength(100)
build.String().Format("email")           // semantic hint
build.String().Enum("red", "green", "blue")
build.String().Const("active")
```

### Numeric Constraints

```go
build.Integer().Min(0)                   // >= 0
build.Integer().Max(100)                 // <= 100
build.Integer().Min(0).Max(100)          // 0-100
build.Number().ExclusiveMin(0)           // > 0
build.Number().ExclusiveMax(1)           // < 1
build.Number().MultipleOf(0.5)           // 0, 0.5, 1, 1.5, ...
```

### Composition

```go
// Exactly one must match
build.OneOf(
    build.String().Schema(),
    build.Integer().Schema(),
)

// At least one must match
build.AnyOf(
    build.String().Schema(),
    build.Null().Schema(),
)

// All must match (intersection)
build.AllOf(
    build.Object().Prop("id", build.String()).Schema(),
    build.Object().Prop("name", build.String()).Schema(),
)

// Must not match
build.Not(build.Null().Schema())
```

### Discriminated Unions

Tagged unions with explicit type field:

```go
build.Union("type").
    Case("circle", build.Object().
        Prop("radius", build.Number()).
        Schema()).
    Case("rectangle", build.Object().
        Prop("width", build.Number()).
        Prop("height", build.Number()).
        Schema()).
    Schema()
```

### References

```go
// Reference to a definition
build.Ref("#/$defs/Address")

// Schema with definitions
build.Object().
    Prop("home", build.Ref("#/$defs/Address")).
    Prop("work", build.Ref("#/$defs/Address")).
    Def("Address", build.Object().
        Prop("street", build.String()).
        Prop("city", build.String()).
        Schema()).
    Schema()
```

### Recursive Schemas

```go
// Tree node that references itself
build.Recursive("Node",
    build.Object().
        Prop("value", build.Any()).
        Prop("children", build.Array().ItemsRef("Node")).
        Schema())
```

### Metadata

```go
build.String().
    Title("Username").
    Desc("The user's display name").
    Default("anonymous").
    Example("alice").
    Schema()

build.String().Nullable()    // can be null
```

### Semantic Formats

Formats are hints—strings that describe what the data represents:

```go
build.String().Format("email")
build.String().Format("uuid")
build.String().Format("url")
build.String().Format("date-time")
build.String().Format("date")
build.String().Format("ipv4")
build.String().Format("ipv6")
build.Integer().Format("int32")
build.Integer().Format("int64")
```

---

## Design Principles

1. **Shapes are data, not behavior.** Schema is a struct with no methods.
2. **Separation of concerns.** Core defines shapes. Other packages operate on
   them.
3. **Portability over features.** Only include what maps to JSON Schema.
4. **Single source of truth.** Define once, use everywhere.
5. **Immutability.** Builders produce schemas. Schemas don't change after
   creation.
6. **Composition over inheritance.** Combine shapes with `AllOf`, `OneOf`,
   `AnyOf`.
