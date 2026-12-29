# ALTO Code Slicer

Code Slicer takes an excerpt of source code by line, by text, or by a named
declaration, and keeps its exact bytes, its language, and its line numbers in
the original file.

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString(<<<'PHP'
    final class Invoice
    {
        public function total(): int
        {
            return 120;
        }
    }
    PHP, 'php');

$slice = $source->slice()->method('total');

echo "Lines {$slice->startLine()} to {$slice->endLine()}:\n";
echo $slice->content();
```

```text
Lines 3 to 6:
    public function total(): int
    {
        return 120;
    }
```

An excerpt copied by hand drifts as soon as the file changes. Code Slicer
loads the complete source once and narrows it step by step: by line numbers,
by literal text, or by a named declaration such as a PHP method, a CSS rule,
or a Twig block. Each step returns a new slice, and the source and earlier
slices stay as they were.

Highlighting and rendering belong to the code that receives the slice: it gets
the selected text, the complete source, and the byte range between them.

## Documentation

- [Installation](installation.md): install the package and check the runtime.
- [Getting started](getting-started.md): show a method from a file with its
  line numbers.
- [Sources](sources.md): load a file or a string and set its language.
- [Lines and text](lines-and-text.md): cut any text by line numbers or
  literal markers.
- [Declarations](declarations.md): select classes, methods, functions, CSS
  rules, and Twig blocks by name.
- [Positions](positions.md): read line numbers and byte ranges, and project a
  slice onto the complete source.
- [Selectors](selectors.md) and [languages](languages/index.md) list the operations available for each language.
