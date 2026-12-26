Changelog
=========

3.2.2 (2026-12-26)

- `isValid()` no longer accepts an address with a line break at the end, e.g. "a@example.com\n". Use `trim()` first, if you read addresses line by line e.g. from a file

3.2.1 (2026-12-23)

- accept "0" as the part before the "@", e.g. "0@example.com"
- ignore MX records with an invalid priority or target when checking for null MX records
- the Composer dist archive no longer ships "infection.json5", "phpstan.neon.dist", "phpunit.xml.dist" and "renovate.json"

3.2.0 (2026-04-23)

- add additional example and typo domains for email validation
- handle RFC 7505 null MX records as DNS errors (#33)
- add optional punycode conversion toggle to `isValid()` (#34)
- expand CI matrix to PHP 7.1-8.5 and fix cross-version test/runtime failures

3.1.0 (2020-01-27)

- add "getMailParts()"


3.0.2 (2019-01-03)

- replace "true/punycode" with "symfony/polyfill-intl-idn"
- use phpcs fixer


3.0.1 (2018-10-19)

- fix "isDnsError()"
- update "isTemporaryDomain()"


3.0.0 (2017-12-23)

- remove "Portable UTF8"

  -> this is a breaking change without API-changes - but the requirement
  from "Portable UTF8" has been removed


2.0.0 (2017-12-01)

- "php": ">=7.0"
  * drop support for PHP < 7.0
  * use "strict_types"
