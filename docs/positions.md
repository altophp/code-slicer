# Positions

A slice records the byte offsets and line numbers of an excerpt in the
original file.

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString("name: shop\ncurrency: EUR\ntimezone: UTC\n", 'yaml', 'config/shop.yaml');

$currency = $source->slice()->fromLine('currency:')->throughLine('currency:');

echo $currency->sourceName().':'.$currency->startLine()."\n";
echo $currency->range()->start.'-'.$currency->range()->end."\n";
echo $currency->content()."\n";
```

```text
config/shop.yaml:2
11-24
currency: EUR
```

The content of a slice is the exact bytes between two offsets of the source.
Its line numbers are those of the source, so they survive every narrowing. A
consumer that needs the context, such as a highlighter that reads the whole
file to color one method, works on the complete source and keeps what falls
inside the range.

## Line numbers

- `startLine()` (int): the line of the first byte of the slice.
- `endLine()` (int): the line of the last byte of the slice.
- `lineCount()` (int): the number of lines the slice touches, 0 for an empty
  slice.

Lines count from 1 at the top of the source. A slice that starts or ends in
the middle of a line counts that line.

### Empty slices

Boundary selectors and line selectors can return an empty slice, for example
`afterLine()` on the last line. An empty slice keeps a position:

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString("first\nsecond\nthird");

$empty = $source->slice()->afterLine('third');

var_dump($empty->content(), $empty->lineCount(), $empty->startLine(), $empty->endLine());
```

```text
string(0) ""
int(0)
int(3)
int(3)
```

## Byte ranges

`range()` returns a `SourceRange` with two public integer properties:

- `start`: the offset of the first byte, included;
- `end`: the offset after the last byte, excluded.

The content of a slice is `substr($source, $start, $end - $start)`. Offsets
count bytes, so a multibyte character moves the end by more than one:

```php
use Alto\Code\Slicer\CodeSource;

$range = CodeSource::fromString("café = 1\n")->slice()->before(' =')->range();

echo $range->start.'-'.$range->end."\n";
```

```text
0-5
```

`contains($range)` returns `true` when the given range lies inside the
receiver, boundaries included. An empty range at either end counts as inside.

## Project onto the complete source

`source()` returns the `CodeSource` the slice was cut from, with the complete
content. Analyze that content, then keep what falls inside the range. Here
PHP's own tokenizer reads the whole file, and the range picks the variables of
one method:

```php
use Alto\Code\Slicer\CodeSource;

$code = "<?php\n".<<<'PHP'
    final class Checkout
    {
        public function add(int $price): void
        {
            $this->prices[] = $price;
        }

        public function total(int $vat): int
        {
            return array_sum($this->prices) * $vat;
        }
    }
    PHP;

$total = CodeSource::fromString($code, 'php')->slice()->method('total');
$range = $total->range();

foreach (PhpToken::tokenize($total->source()->content()) as $token) {
    if ($token->is(T_VARIABLE) && $token->pos >= $range->start && $token->pos < $range->end) {
        echo $token->text.' on line '.$token->line."\n";
    }
}
```

```text
$vat on line 9
$this on line 11
$vat on line 11
```

The tokens of `add()` stay out, and the line numbers of the tokenizer match
those of the slice because both count from the same source.

A slice also carries the identity of its source: `language()` returns its
`Language` or `null`, and `sourceName()` returns its name or `null`.

## Check source ranges

- `new SourceRange($start, $end)` throws
  `Alto\Code\Slicer\Exception\InvalidSourceRange` when `$start` is negative or
  `$end` is lower than `$start`. A range built by hand knows no source; take
  ranges from slices to stay inside one.
- Create slices through `CodeSource::slice()`, `CodeSource::lines()`, and the
  selectors. The `CodeSlice` constructor is internal.
