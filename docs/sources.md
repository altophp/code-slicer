# Sources

A source holds the complete text of a file or a string, with the language
that decides which declarations can be found in it. Every selection starts
from a source. Run these examples in a scratch directory. They write
`cart.html.twig` and `console`.

```php
use Alto\Code\Slicer\CodeSource;

file_put_contents('cart.html.twig', "{% block title %}Your cart{% endblock %}\n");

$source = CodeSource::fromFile('cart.html.twig');

echo $source->language()?->slug."\n";
echo $source->name()."\n";
echo $source->lineCount()."\n";
```

```text
twig
cart.html.twig
1
```

A file brings its language through its name; a string gets one only when you
name it. Without a language, line and text selection still work. Selecting a
declaration by name needs one of five languages: PHP, JavaScript, TypeScript,
CSS, or Twig.

## Load a file

`CodeSource::fromFile()` reads the whole file when it is called and returns a
`CodeSource`. Later changes to the file reach a source only when you load it
again.

- `$path` (string): the file to read, absolute or relative to the working
  directory.
- `$language` (`Language`, string, or `null`, `null`): with `null`, the
  language comes from the file name; otherwise it is a slug or a `Language`.

`Language` is `Alto\Language\Language`, the language object of
`alto/language`.

The file name decides the language from its last known extension:
`cart.html.twig` is Twig, `Checkout.php.dist` is PHP. A name with no known
extension gives a `null` language. Pass the language for such a file, such as
the `bin/console` script of a Symfony application:

```php
use Alto\Code\Slicer\CodeSource;

file_put_contents('console', "#!/usr/bin/env php\n<?php\n\nfinal class Kernel\n{\n}\n");

$detected = CodeSource::fromFile('console');
$explicit = CodeSource::fromFile('console', 'php');

var_dump($detected->language()?->slug);
var_dump($explicit->language()?->slug);
```

```text
NULL
string(3) "php"
```

## Load a string

`CodeSource::fromString()` keeps the code byte for byte and returns a
`CodeSource`.

- `$code` (string): the source text.
- `$language` (`Language`, string, or `null`, `null`): a slug or a
  `Language`; with `null`, the source has no language.
- `$name` (string or `null`, `null`): a label for display.

A string brings no file name, so its language stays `null` until you pass
one:

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'JS'
    export function formatPrice(amount) {
        return `${amount} EUR`;
    }
    JS;

$source = CodeSource::fromString($code, 'javascript', 'assets/price.js');

echo $source->slice()->function('formatPrice')->content()."\n";
```

```text
export function formatPrice(amount) {
    return `${amount} EUR`;
}
```

PHP code works with or without its `<?php` opening tag, which keeps short
snippets short.

## Languages

The string form of `$language` is a slug of `alto/language`, matched exactly:
`php`, `javascript`, `typescript`, `css`, `twig`, `yaml`, `markdown`. File
extensions and aliases such as `js` or `ts` fail as slugs; pass the slug or
resolve the alias first with `Alto\Language\Languages::resolve('js')`.

Any language, or none, allows [lines and text](lines-and-text.md). The
[declarations](declarations.md) a source offers depend on its language.

## Names

`name()` returns the label of the source, or `null`. `fromFile()` stores the
path as you passed it; `fromString()` stores the `$name` argument. A name
that looks like a path stays a label: Code Slicer reads no file from it. Use
it to caption an excerpt or to link to the file.

## Lines

`lineCount()` returns the number of lines, counted the way an editor counts
them:

- `\n`, `\r\n`, and a lone `\r` each end a line;
- a final line ending opens no extra line;
- an empty source has 1 line.

```php
use Alto\Code\Slicer\CodeSource;

$source = CodeSource::fromString("APP_ENV=prod\r\nAPP_DEBUG=0\r\n", 'dotenv');

echo $source->lineCount()."\n";
echo json_encode($source->lines(2, 2)->content())."\n";
```

```text
2
"APP_DEBUG=0"
```

`content()` returns the complete source with its original line endings. A
slice of whole lines ends before the line ending of its last line.

## Limits and failures

The exceptions live in `Alto\Code\Slicer\Exception`.

- `fromFile()` throws `SourceFileNotReadable` when the path names a missing
  file, a directory, or a file without read permission.
- Both factories throw `UnknownSourceLanguage` for a slug missing from the
  `alto/language` registry.
- A source reads its text once and keeps it: load the file again after it
  changes.

```php
use Alto\Code\Slicer\CodeSource;
use Alto\Code\Slicer\Exception\UnknownSourceLanguage;

try {
    CodeSource::fromString('const total = 0;', 'js');
} catch (UnknownSourceLanguage $exception) {
    echo $exception->getMessage()."\n";
}
```

```text
Unknown source language "js".
```
