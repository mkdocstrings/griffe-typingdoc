# griffe\_typingdoc

Griffe TypingDoc package.

Griffe extension for PEP 727 - Documentation Metadata in Typing.

Classes:

- **`TypingDocExtension`** –

  Griffe extension that reads documentation from `typing.Doc`.

## TypingDocExtension

```
TypingDocExtension()
```

Bases: `Extension`

Griffe extension that reads documentation from `typing.Doc`.

Methods:

- **`on_attribute_instance`** –

  Post-process Griffe attributes to create their docstring.
- **`on_function_instance`** –

  Post-process Griffe functions to add a parameters section.
- **`on_package`** –

  Post-process Griffe packages recursively (non-yet handled objects only).

### on\_attribute\_instance

```
on_attribute_instance(
    *,
    node: AST | ObjectNode,
    attr: Attribute,
    **kwargs: Any,
) -> None
```

Post-process Griffe attributes to create their docstring.

It applies only for dynamic analysis.

### on\_function\_instance

```
on_function_instance(
    *, node: AST | ObjectNode, func: Function, **kwargs: Any
) -> None
```

Post-process Griffe functions to add a parameters section.

It applies only for dynamic analysis.

### on\_package

```
on_package(*, pkg: Module, **kwargs: Any) -> None
```

Post-process Griffe packages recursively (non-yet handled objects only).
