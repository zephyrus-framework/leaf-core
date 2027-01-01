# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows
[Semantic Versioning](https://semver.org/).

## [1.1.2] - 2027-01-01

### Security

- Requires `zephyrus-framework/core` `^3.20.3` (it was `^3.20`), which requires Latte 3.1.13, PHPMailer 7.5.2 and
  phpdotenv 5.8.1 or later. With an older Latte, a value placed in a link made of several parts, in a `<script>` inside
  an inline `<svg>`, or in a comment or JSON attribute inside `<textarea>` or `<noscript>` could run as script. Leaf
  prints the site's own content and configuration, and no template of the theme puts a visitor's value in one of these
  forms: only a site that builds content written by people it does not trust, through its own template overrides, is
  exposed. A static build sends no mail, and Leaf uses phpdotenv only to load the site's own `.env`.
- Requires `league/commonmark` `^2.12` (it was `^2.11.1`), which limits the Embed extension
  ([GHSA-5gh6-chcf-gvwv](https://github.com/thephpleague/commonmark/security/advisories/GHSA-5gh6-chcf-gvwv)). Leaf
  does not register it: a site is exposed only if its own code does.
- A site updates with `composer update zephyrus-framework/leaf-core -W`; without `-W`, Composer stays on 1.1.1. Under
  PHP 8.4, leaf-core stays on 1.0.x: run `composer update -W zephyrus-framework/core league/commonmark` there.
- What can change: in a template override, `href="{$base}{$path}"` drops a `$path` that has a colon with no `/`, `?` or
  `#` before it; join the values, `href="{$base . $path}"`, which also has the whole address checked for a dangerous
  scheme, but not for a link to another site (full list in the
  [core upgrade guide](https://github.com/zephyrus-framework/core/blob/v3.20.3/UPGRADE.md#from-3202-to-3203)). A double
  quote never closed in `.env` now stops the build. commonmark 2.12 and 2.13 render a few things differently, such as
  links next to brackets, `*` next to `~` and empty front matter (see its
  [releases](https://github.com/thephpleague/commonmark/releases)).

## [1.1.1] - 2026-12-23

### Security

- Requires `league/commonmark` `^2.11.1` (it was `^2.10.2`): about 32 KB of Markdown made of many small tables could
  exhaust PHP's memory
  ([GHSA-3jp3-hwvj-8g9p](https://github.com/thephpleague/commonmark/security/advisories/GHSA-3jp3-hwvj-8g9p)). Only a
  site that builds Markdown written by people it does not trust is exposed. A site updates with
  `composer update zephyrus-framework/leaf-core -W`; without `-W`, Composer keeps the locked commonmark and stays on
  1.1.0. From 2.10.16, commonmark links bare URLs and reads tables more closely to GitHub (see its
  [releases](https://github.com/thephpleague/commonmark/releases)): check a page that relies on either. Under PHP 8.4,
  leaf-core stays on 1.0.x: run `composer update league/commonmark` there.

## [1.1.0] - 2026-12-20

### Changed

- Requires PHP 8.5 or later and `zephyrus-framework/core` `^3.20`, which raises its PHP floor to 8.5 and changes
  nothing else (see the
  [core 3.20.0 changelog](https://github.com/zephyrus-framework/core/blob/v3.20.0/CHANGELOG.md#3200---2026-12-20)).
  A site on PHP 8.5 or later updates with `composer update zephyrus-framework/leaf-core -W`. Under PHP 8.4, Composer
  keeps the site on 1.0.x. The Binary tier does not change: CLI v1.0.1 embeds leaf-core 1.0.1 and builds with PHP 8.4
  or later.

## [1.0.1] - 2026-12-07

### Security

- Requires `zephyrus-framework/core` `^3.19`, which brings `phpmailer/phpmailer` `^7.4`: PHPMailer 7.4.0 fixes eight
  published advisories that 6.x does not get (see the
  [core 3.19.0 changelog](https://github.com/zephyrus-framework/core/blob/v3.19.0/CHANGELOG.md#3190---2026-12-04)).
  A site updates with `composer update zephyrus-framework/leaf-core -W`; without `-W`, Composer keeps PHPMailer
  6.12.0 locked and refuses the update. A static build never sends mail, so a site's pages do not change.

### Changed

- A locale that is not a locale tag in `config.yml` (`localization.locale`, or an entry of
  `localization.supported_locales` such as `../escaped`) is refused with core's message, as it already was with core
  3.18.1 installed: `field 'supportedLocales[1]' has invalid value "../escaped": must be a locale tag, such as fr or
  pt-BR.` A tag that core accepts and Leaf refuses (`fr_ca`) keeps Leaf's message.

## [1.0.0] - 2026-11-26

First stable version. From here on, what is public does not break before 2.0: see
[Versioning and stability](https://leaf.ophelios.com/getting-started/versioning/).
Moving from 0.1.x: see [UPGRADE.md](UPGRADE.md).

### Changed

- A locale listed twice in `localization.supported_locales` is now refused at startup, after the
  codes are lowercased (`en` and `EN` are the same locale). The refusal reads:
  `Configuration section 'localization' field 'supported_locales' has invalid value "en": listed once; locale codes are compared in lower case, so "EN" and "en" are the same locale.`
  (with the offending code in place of `en`).
- The helper classes `Leaf\Content\SlugTitle`, `Leaf\Localization\LocaleCode`, `Leaf\LeafLatteExtension` and `Leaf\FileWatcher` are now `@internal` and are no longer part of the public API.
- Front matter is always read by symfony/yaml (YAML 1.2), whether or not the PHP `yaml` extension is installed: on a host that had it, `yes`, `no`, `on` and `off` were booleans and `!!binary` stayed encoded.

### Fixed

- A numeric front matter `title` (`title: 2024`) is now indexed as a string, and a non-scalar one, or text that is not valid UTF-8, falls back to the title taken from the slug, so the page no longer vanishes from search.
- A build whose search index cannot be encoded as JSON now fails with a message naming `search.json` instead of writing an empty file and reporting success.
- The search index text extraction is now bounded, so unusual markup cannot stall or fail a build on a PHP without the PCRE JIT.

## 0.1.x

See the [GitHub Releases](https://github.com/zephyrus-framework/leaf-core/releases).

[1.0.0]: https://github.com/zephyrus-framework/leaf-core/compare/v0.1.12...v1.0.0
