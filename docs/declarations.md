# Declarations

Select a class, a method, a function, a CSS rule, or a Twig block by its
name. The excerpt follows the declaration when the lines around it move.

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'PHP'
    final class OrderMailer
    {
        public function send(Order $order): void
        {
            $this->mailer->send(new OrderEmail($order));
        }
    }

    final class InvoiceMailer
    {
        public function send(Invoice $invoice): void
        {
            $this->mailer->send(new InvoiceEmail($invoice));
        }
    }
    PHP;

$send = CodeSource::fromString($code, 'php')->slice()
    ->class('InvoiceMailer')
    ->method('send');

echo $send->content()."\n";
```

```text
    public function send(Invoice $invoice): void
    {
        $this->mailer->send(new InvoiceEmail($invoice));
    }
```

A selector returns the first declaration of that name inside the current
slice. When a name repeats, narrow to the containing class, at-rule, or block
first, as above with `class('InvoiceMailer')`. Names are case-sensitive,
except CSS at-rule names.

The slice covers the whole declaration:

- from the start of its first line, so it keeps its indentation;
- with the comment, docblock, or attributes written right above it, and the
  decorators of a class;
- through its closing brace or closing tag.

## Selectors by language

The language of the source decides the selectors it offers:

- PHP: `class()`, `method()`;
- JavaScript and TypeScript: `class()`, `method()`, `function()`;
- CSS: `rule()`, `atRule()`;
- Twig: `block()`, `macro()`.

PHP, JavaScript, and TypeScript also offer the boundary selectors described
under [Boundaries](#boundaries).

## PHP

`class()` selects a class, abstract, final, or readonly, with its docblock
and attributes. `method()` selects a method of a class, with its docblock and
attributes. An abstract method ends at its semicolon:

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'PHP'
    abstract class Exporter
    {
        /**
         * Write the rows to the target.
         */
        #[\Override]
        abstract public function export(array $rows): void;
    }
    PHP;

echo CodeSource::fromString($code, 'php')->slice()->method('export')->content()."\n";
```

```text
    /**
     * Write the rows to the target.
     */
    #[\Override]
    abstract public function export(array $rows): void;
```

`class()` and `method()` read classes. Interfaces, traits, enums, and
functions declared outside a class are reachable through
[lines and text](lines-and-text.md).

## JavaScript and TypeScript

The two languages share their selectors. `function()` selects a function
declared with the `function` keyword, and `method()` selects a member of a
class. A function never answers `method()`, and a method never
answers `function()`.

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'TS'
    export function parse<T>(raw: string): T {
        return JSON.parse(raw) as T;
    }

    export class Cart {
        #items: number[] = [];

        async load(url: string): Promise<void> {
            this.#items = await (await fetch(url)).json();
        }

        #reset(): void {
            this.#items = [];
        }
    }
    TS;

$source = CodeSource::fromString($code, 'typescript');

echo $source->slice()->function('parse')->content()."\n\n";
echo $source->slice()->class('Cart')->method('reset')->content()."\n";
```

```text
export function parse<T>(raw: string): T {
    return JSON.parse(raw) as T;
}

    #reset(): void {
        this.#items = [];
    }
```

- `export`, `export default`, and a comment right above a declaration belong
  to it, and so do the decorators of a class or method.
- An anonymous class has no name for `class()`. Its methods remain selectable
  with `method()`.
- A private method `#reset()` answers `method('reset')`.
- Methods may carry `static`, `async`, `get`, `set`, or a generator `*`.
- Generics, parameter types, and return types stay in the slice as written.

A declaration needs a body to be selected. Arrow functions and function
expressions assigned to a variable, object literal methods, TypeScript
overload signatures, abstract members, and interface members are reachable
through [lines and text](lines-and-text.md).

## CSS

`rule()` selects a rule by its selector, written out in full. A selector list
is one selector: `rule('.button, .button--ghost')` selects the rule of that
list. `atRule()` selects an at-rule by its name, with or without `@`, and
optionally by its prelude:

```php
use Alto\Code\Slicer\CodeSource;

$css = <<<'CSS'
    .checkout {
        display: grid;
    }

    @media (width >= 48rem) {
        /* Summary next to the form. */
        .checkout {
            grid-template-columns: 2fr 1fr;
        }
    }
    CSS;

$wide = CodeSource::fromString($css, 'css')->slice()
    ->atRule('media', '(width >= 48rem)')
    ->rule('.checkout');

echo $wide->content()."\n";
```

```text
    /* Summary next to the form. */
    .checkout {
        grid-template-columns: 2fr 1fr;
    }
```

### Matching

- Selectors and preludes match their text after whitespace runs collapse to
  one space: `.a > .b` and `.a>.b` are two different selectors.
- A rule nested with `&`, such as `&:hover`, answers its own text,
  `rule('&:hover')`.
- At-rule names ignore case: `atRule('MEDIA')` finds `@media`.
- Without a prelude, `atRule('media')` takes the first `@media` of the slice.
- An at-rule without a block, such as `@import`, ends at its semicolon.

A comment right above a rule, with no blank line between, belongs to the rule.

## Twig

`block()` selects a block through its `endblock`, nested blocks included, and
`macro()` selects a macro through its `endmacro`. Narrow to a parent block to
reach a nested one:

```php
use Alto\Code\Slicer\CodeSource;

$twig = <<<'TWIG'
    {% extends 'base.html.twig' %}

    {% block title 'Your order' %}

    {% block body %}
        <section class="checkout">
            {# Total of the cart. #}
            {% block summary %}
                <strong>{{ cart.total }} EUR</strong>
            {% endblock %}
        </section>
    {% endblock body %}
    TWIG;

$source = CodeSource::fromString($twig, 'twig');

echo $source->slice()->block('title')->content()."\n\n";
echo $source->slice()->block('body')->block('summary')->content()."\n";
```

```text
{% block title 'Your order' %}

        {# Total of the cart. #}
        {% block summary %}
            <strong>{{ cart.total }} EUR</strong>
        {% endblock %}
```

- A block written on one tag, `{% block title 'Your order' %}`, ends with
  that tag.
- `{% endblock %}` and `{% endblock body %}` both close a block.
- A Twig comment right above a block or a macro belongs to it.
- Whitespace control, `{%-` and `-%}`, keeps the tag recognized.
- A closing tag written inside a quoted string or a comment leaves the block
  open.

Component tags such as `<twig:Alert>` are HTML-like markup: select them with
[lines and text](lines-and-text.md).

## Boundaries

Four selectors cut next to a declaration rather than around it, in PHP,
JavaScript, and TypeScript. The declaration they find stays out of the slice:

- `beforeNextClass()`: from the start of the slice to the first class;
- `beforeNextMethod()`: from the start of the slice to the first method;
- `beforeMethod($name)`: from the start of the slice to the named method;
- `afterMethod($name)`: from the end of the named method to the end of the
  slice.

They show what sits between declarations, such as the properties of a class:

```php
use Alto\Code\Slicer\CodeSource;

$code = <<<'PHP'
    final class Checkout
    {
        private array $prices = [];
        private int $discount = 0;

        public function total(): int
        {
            return array_sum($this->prices) - $this->discount;
        }
    }
    PHP;

$properties = CodeSource::fromString($code, 'php')->slice()
    ->class('Checkout')
    ->after("{\n")
    ->beforeNextMethod();

echo $properties->content();
```

```text
    private array $prices = [];
    private int $discount = 0;

```

`after("{\n")` drops the opening brace of the class. The slice keeps the
blank line above the method, because the method starts on the next line.

## Limits and failures

Compiling, type-checking, and repairing code stay outside the selectors: they
read tokens and find the declarations of well-formed code.

Each failure throws, and the source and earlier slices stay as they were.
Both exceptions live in `Alto\Code\Slicer\Exception`:

- `SourceSymbolNotFound` when no declaration of that name lies wholly inside
  the current slice;
- `UnsupportedSourceLanguage` when the source has no language, a language
  without declarations, or a language without this kind of declaration, such
  as `method()` on CSS.

```php
use Alto\Code\Slicer\CodeSource;
use Alto\Code\Slicer\Exception\SourceSymbolNotFound;
use Alto\Code\Slicer\Exception\UnsupportedSourceLanguage;

$css = CodeSource::fromString(".button { color: teal; }\n", 'css');

try {
    $css->slice()->rule('.link');
} catch (SourceSymbolNotFound $exception) {
    echo $exception->getMessage()."\n";
}

try {
    $css->slice()->method('render');
} catch (UnsupportedSourceLanguage $exception) {
    echo $exception->getMessage()."\n";
}
```

```text
No rule named ".link" was found in the current slice.
Language "css" has no methods to select.
```
