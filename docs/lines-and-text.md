# Lines and text

Use line numbers for a fixed range or literal markers to follow an excerpt
as the file changes. Both work with plain text and any programming language.

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'PHP'
    $cart = new Cart();

    // example:start
    $cart->add('Notebook', 1200);
    $cart->add('Pencil', 150);
    // example:end

    $cart->checkout();
    PHP;

$example = CodeSource::fromString($code)->slice()
    ->afterLine('// example:start')
    ->beforeLine('// example:end');

echo $example->content()."\n";
```

```text
$cart->add('Notebook', 1200);
$cart->add('Pencil', 150);
```

Each search looks for the first exact, case-sensitive match within the
current slice. Here the two marker lines stay outside the result.

## Line numbers

`lines()` returns the slice of the lines from `$start` to `$end`, both
included. It works on a source and on a slice:

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString("name: shop\nlocale: en\ncurrency: EUR\ntimezone: UTC\n", 'yaml');

$settings = $source->lines(2, 4);
$money = $settings->lines(3, 3);

echo $money->content()."\n";
```

```text
currency: EUR
```

Line numbers always count from the top of the source, even on a slice: line 3
of `$settings` is line 3 of the file. The slice leaves out the line ending of
its last line. On a slice, the lines must fit inside it.

## Text markers

`after()` keeps what follows the first match of the text, and `before()` keeps
what precedes it. The match itself stays out of the slice, and the cut falls on
the exact bytes, in the middle of a line if needed:

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString("Customer: Ada\nTotal: 42 EUR\nStatus: paid\n");

$amount = $source->slice()->after('Total: ')->before(' EUR');

echo $amount->content()."\n";
echo $amount->startLine()."\n";
```

```text
42
2
```

Order the calls by position in the text. Each search starts at the beginning
of the current slice, so `before(' EUR')` finds the `EUR` that follows
`Total: `.

## Whole lines

Four selectors find the first line that contains the text and cut at a line
boundary, so the result holds whole lines:

- `fromLine()`: starts at the matching line, which stays in;
- `afterLine()`: starts on the line below the matching line;
- `throughLine()`: ends at the matching line, which stays in;
- `beforeLine()`: ends on the line above the matching line.

The text may sit anywhere in the line: `'<form '` matches an indented
`<form action="/orders">`. Keep the marker lines when they belong to the
excerpt, such as the tags of an element:

```php
use Alto\Code\Slicer\CodeSource;

$html = <<<'HTML'
    <main>
        <form action="/orders" method="post">
            <input name="email" type="email" required>
            <button type="submit">Confirm</button>
        </form>
        <p>Payment is collected on confirmation.</p>
    </main>
    HTML;

$form = CodeSource::fromString($html, 'html')->slice()
    ->fromLine('<form ')
    ->throughLine('</form>');

echo $form->content()."\n";
```

```html
    <form action="/orders" method="post">
        <input name="email" type="email" required>
        <button type="submit">Confirm</button>
    </form>
```

The slice starts at the beginning of the line, so it keeps the indentation of
the file. For markers that only delimit an excerpt, such as
`// example:start`, `afterLine()` and `beforeLine()` keep what lies between
them, as in the first example on this page.

## Limits and failures

- A marker matches text, never structure. `throughLine('</div>')` ends at the
  first closing tag, even inside a nested element: for nested structures, use
  a [declaration](declarations.md) when the language has one.
- When the matching line starts before the current slice, `fromLine()` keeps
  the start of the slice; when it ends after the slice, `throughLine()` keeps
  the end of the slice.
- `afterLine()` on the last line, or `beforeLine()` on the first, returns an
  empty slice.

Each failure throws, and the source and earlier slices stay as they were.
`SourceTextNotFound` and `InvalidSourceRange` live in
`Alto\Code\Slicer\Exception`:

- `SourceTextNotFound` when the text has no match inside the current slice;
- `InvalidSourceRange` when a line number is below 1, past the last line, or
  outside the current slice, or when `$end` is lower than `$start`;
- `InvalidArgumentException` for an empty text, or for a text with a line
  break given to a line selector.

```php
use Alto\Code\Slicer\CodeSource;
use Alto\Code\Slicer\Exception\SourceTextNotFound;

$section = CodeSource::fromString("# Install\n\nRun composer.\n\n# Usage\n", 'markdown')
    ->slice()
    ->beforeLine('# Usage');

try {
    $section->fromLine('# Usage');
} catch (SourceTextNotFound $exception) {
    echo $exception->getMessage()."\n";
}
```

```text
Text "# Usage" was not found in the current slice.
```
