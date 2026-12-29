# Getting started

Take a method out of a PHP file by its name and print it with the line
numbers it has in the file. The same two selectors find it again after the
file changes.

## Load the file

Use a fresh Composer project for this example. Save the script as `excerpt.php`
next to `vendor/` and run `php excerpt.php` from that directory. The script
writes `Checkout.php` and replaces any existing file with the same name.

```php
<?php

declare(strict_types=1);

require __DIR__.'/vendor/autoload.php';

use Alto\Code\Slicer\CodeSource;

file_put_contents('Checkout.php', "<?php\n\n".<<<'PHP'
    namespace App;

    final class Checkout
    {
        private array $prices = [];

        public function add(int $price): void
        {
            $this->prices[] = $price;
        }

        /**
         * Total with 20% VAT, in cents.
         */
        public function total(): int
        {
            return (int) round(array_sum($this->prices) * 1.2);
        }
    }

    PHP);

$source = CodeSource::fromFile('Checkout.php');

echo "{$source->language()?->name}, {$source->lineCount()} lines\n";
```

```text
PHP, 21 lines
```

`fromFile()` reads the file once and finds its language from the `.php`
extension. The language is what makes PHP classes and methods selectable.

## Select the method

Narrow to the class, then to the method:

```php
// Continued from the previous snippet.

$total = $source->slice()->class('Checkout')->method('total');

echo "total() spans lines {$total->startLine()} to {$total->endLine()}\n";
```

```text
total() spans lines 14 to 20
```

The method starts at its docblock and ends at its closing brace. Line numbers
count from the top of the file, whatever selectors came before.

## Number the lines

The slice content keeps the indentation of the file. Number each line from
the first line of the slice:

```php
// Continued from the previous snippet.

$number = $total->startLine();

foreach (explode("\n", $total->content()) as $line) {
    printf("%3d | %s\n", $number++, $line);
}
```

```text
 14 |     /**
 15 |      * Total with 20% VAT, in cents.
 16 |      */
 17 |     public function total(): int
 18 |     {
 19 |         return (int) round(array_sum($this->prices) * 1.2);
 20 |     }
```

The numbers match what an editor shows for `Checkout.php`, so a reader can
find the code in the file.

## Follow the file when it changes

Add an import above the class, load the file again, and repeat the selection:

```php
// Continued from the previous snippet.

$code = file_get_contents('Checkout.php');
file_put_contents('Checkout.php', str_replace("namespace App;\n", "namespace App;\n\nuse Countable;\n", $code));

$moved = CodeSource::fromFile('Checkout.php')->slice()->class('Checkout')->method('total');

echo "total() now spans lines {$moved->startLine()} to {$moved->endLine()}\n";
echo "The first source still says {$total->startLine()}\n";
```

```text
total() now spans lines 16 to 22
The first source still says 14
```

The selectors name the method, so the excerpt follows it. A source holds the
text it read, so a slice taken before the change keeps the old content and
line numbers.

---

To highlight the excerpt in context, use the [byte range](positions.md)
to locate the method in the complete source.
