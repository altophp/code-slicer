# Installation

Code Slicer runs on PHP 8.4 or later with the `tokenizer` extension, which
reads PHP declarations. Composer also installs `alto/language`, the registry
that maps file names and slugs to languages.

## Install the package

```bash
composer require alto/code-slicer
```

## Check the installation

Save this script as `check.php` next to the `vendor` directory:

```php
<?php

declare(strict_types=1);

require __DIR__.'/vendor/autoload.php';

use Alto\Code\Slicer\CodeSource;

$code = "final class Health\n{\n    public function check(): bool\n    {\n        return true;\n    }\n}\n";

$slice = CodeSource::fromString($code, 'php')->slice()->method('check');

echo "check() starts on line {$slice->startLine()}\n";
```

Run `php check.php`:

```text
check() starts on line 3
```

The script resolves the `php` slug through `alto/language` and reads the
method with the tokenizer, so a correct line proves the whole chain works. A
framework application loads the autoloader for you; keep the `require` line
for a standalone script.
