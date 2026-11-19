
# KSPCompiler — Command Return Type Definitions (ReturnType)

## Overview

KSPCompiler defines the return types of built-in commands
using the `ReturnType` property in YAML.

Some KSP commands can be evaluated as multiple types,
depending on the expression evaluation context.

To represent this behavior, `ReturnType` supports
a combination of acceptable evaluation types rather
than only a single return type.

Internally, KSPCompiler represents these types as bit flags
(`DataTypeFlag`) and uses them for type checking during
semantic analysis.

## Type Symbols

| Symbol | Meaning |
|---|---|
| `I` | Integer |
| `R` | Real |
| `S` | String |
| `B` | Boolean (compiler-internal representation) |
| `V` | Void (no return value) |

`B` is not a user-declarable data type in KSP.
It is an internal type introduced by KSPCompiler to represent
Boolean results in conditional expression evaluation.

## Multiple Return Types

Multiple acceptable evaluation types are separated by `||`.

Examples:

- `I||S`: Can be evaluated as Integer or String
- `R||S`: Can be evaluated as Real or String
- `I||S||R`: Can be evaluated as Integer, String, or Real

The `||` separator represents a set of acceptable types.
It does not indicate logical OR operations or evaluation priority.

Therefore, the following definitions are semantically equivalent:

    S||R
    R||S

The order of type symbols has no semantic significance.

## String Evaluation

KSP supports string concatenation using the `&` operator.

Integer, Real, and String values can be concatenated.

Example:

    declare @stringValue := 1 & " Hello " & 1.23

Result:

    "1 Hello 1.23"

This is conceptually equivalent to the following C# code:

    var stringValue = $"{1} Hello {1.23}";

KSP command return values can also participate in
expression evaluation.

For built-in commands returning ordinary values,
KSPCompiler's symbol definitions include `S`
to indicate that the result can be evaluated as a String.

This rule does not apply to Boolean (`B`) results.

## Special Handling of Boolean

KSP does not provide a user-declarable Boolean data type.

However, conditional statements such as `if`
internally evaluate truth values.

KSPCompiler models these results using the internal
Boolean type symbol `B`.

Example:

    if (array_equal(%arr1, %arr2))
        { ... }
    end if

The return type of `array_equal` is `B`.

Commands returning Boolean results cannot be concatenated
using the string concatenation operator `&`.

Therefore, `S` must not be added to Boolean-only return
type definitions.

## Void Type

`V` indicates that a command does not return a value.

Such commands do not provide a value that can be used
as an ordinary expression result.

## YAML Examples

    Name: abs
    ReturnType: I||S||R

    Name: array_equal
    ReturnType: B

    Name: int_to_real
    ReturnType: R||S

## Historical Background

The custom notation, such as `I||S||R`,
originated in KSPSyntaxParser, the predecessor of KSPCompiler.

KSPSyntaxParser used TSV files to manage symbol definitions.

KSPCompiler retains this notation for compatibility
with the original symbol definition format.

Internally, the notation is converted into
`DataTypeFlag` bit flags.
