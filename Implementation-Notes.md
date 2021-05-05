# Differences / Implementation Notes

- named arguments (e.g. `|filter(param = value)`) are not supported. See [#410](https://github.com/twigjs/twig.js/issues/410)
- currently twig.js does not have the same auto-escaping that Twig does.

## Feature Support

### Built-in Tags

Docs: [Twig 3.x tags](https://twig.symfony.com/doc/3.x/tags/index.html)<br />
Example syntax: `{% tagName %}`

 - `apply`: ???
 - `autoescape`: ???
 - `block`: _Supported_
 - `cache`: ???
 - `deprecated`: ???
 - `do`: ???
 - `embed`: _Supported_
 - `extends`: _Supported_
 - `flush`: N/A
 - `for`: _Supported_
 - `from`: _Supported_
 - `if`: _Supported_
 - `import`: _Supported_
 - `include`: _Supported_
 - `macro`: _Supported_
 - `sandbox`: ???
 - `set`: _Supported_
 - `use`: _Supported_
 - `verbatim`: _Supported_
 - `with`: _Supported_

### Built-in Filters

Docs: [Twig 3.x filters](https://twig.symfony.com/doc/3.x/filters/index.html)<br />
Example syntax: `{{ variable|filterName }}`

 - `abs`: _Supported_
 - `batch`: _Supported_
 - `capitalize`: _Supported_
 - `column`: ???
 - `convert_encoding`: N/A
 - `country_name`: ???
 - `currency_name`: ???
 - `currency_symbol`: ???
 - `data_uri`: ???
 - `date`: _Supported_
 - `date_modify`: _Supported_
 - `default`: _Supported_
 - `escape`: _Supported_
 - `filter`: _Supported_
 - `first`: _Supported_
 - `format`: _Supported_
 - `format_currency`: ???
 - `format_date`: ???
 - `format_datetime`: ???
 - `format_number`: ???
 - `format_time`: ???
 - `html_to_markdown`: ???
 - `inky_to_html`: ???
 - `inline_css`: ???
 - `join`: _Supported_
 - `json_encode`: _Supported_
 - `keys`: _Supported_
 - `language_name`: ???
 - `last`: _Supported_
 - `length`: _Supported_
 - `locale_name`: ???
 - `lower`: _Supported_
 - `map`: ???
 - `markdown_to_html`: ???
 - `merge`: _Supported_
 - `nl2br`: _Supported_
 - `number_format`: _Supported_
 - `raw`: ???
 - `replace`: _Supported_
 - `reverse`: _Supported_
 - `round`: _Supported_
 - `slice`: _Supported_
 - `sort`: _Supported_
 - `spaceless`: _Supported_
 - `split`: _Supported_
 - `striptags`: _Supported_
 - `timezone_name`: ???
 - `title`: _Supported_
 - `trim`: _Supported_
 - `u`: ???
 - `upper`: _Supported_
 - `url_encode`: _Supported_
    
### Built-in Functions

Docs: [Twig 3.x functions](https://twig.symfony.com/doc/3.x/functions/index.html)<br />
Example syntax: `{{ functionName(arguments) }}`

 - `attribute`: ???
 - `block`: ???
 - `constant`: ???
 - `cycle`: ???
 - `date`: ???
 - `dump`: ???
 - `html_classes`: ???
 - `include`: Throws error: "include function does not exist and is not defined in the context" https://github.com/twigjs/twig.js/issues/392
 - `max`: ???
 - `min`: ???
 - `parent`: ???
 - `random`: ???
 - `range`: ???
 - `source`: ???
 - `country_timezones`: ???
 - `template_from_string`: ???

### Built-in Tests

Docs: [Twig 3.x tests](https://twig.symfony.com/doc/3.x/tests/index.html)<br />
Example syntax: `{{ expression is testName }}`

 - `constant`: 
 - `defined`: _Supported_
 - `divisibleby`: _Supported_
 - `empty`: _Supported_
 - `even`: _Supported_
 - `iterable`: _Supported_ 
 - `null` / `none`: _Supported_
 - `odd`: _Supported_
 - `sameas`: _Supported_
    
### Built-in Operators

Docs: [Twig 3.x operators](https://twig.symfony.com/doc/3.x/templates.html#expressions)<br />
Example syntax: `{{ expression operator expression }}`

 - `in`: _Supported_
 - `is`: _Supported_
 - Math (`+`, `-`, `/`, `%`, `*`, `**`): _Supported_
 - Logic (`and`, `or`, `not`, `()`): _Supported_
 - Bitwise (`b-and`, `b-or`, `b-xor`): _Supported_
 - Comparisons (`==`, `!=`, `<`, `>`, `>=`, `<=`, `===`): _Supported_
 - Others (`..`, `|`, `~`, `.`, `[]`, `?:`): _Supported_
 - Null-coalescing (`??`): _Supported_
 