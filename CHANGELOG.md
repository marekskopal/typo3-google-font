# Changelog

All notable changes to `ms_google_font` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.3] - 2026-12-13

### Added

- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Google Font - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages` in place of the deprecated `ext_emconf.php`.
- GitHub Actions CI workflow running PHPStan and PHPCS, aligned with `typo3-mcp-server`: PHPStan runs on PHP 8.2/8.4 against both TYPO3 13 and 14, plus a `composer audit` job that fails on any published advisory against a resolved dependency.
- GitHub Actions workflow running the Playwright browser tests.
- `.gitattributes` that normalises line endings and excludes development files from distribution archives.

### Changed

- Development dependencies updated (PHPStan ^2.4, PHPUnit ^12.5, slevomat/coding-standard ^8.32, shipmonk/phpstan-rules ^4.4 and related PHPStan extensions).

### Fixed

- `ext_emconf.php` and `composer.json` (`extra.typo3/cms.version`) declare version 1.2.2, matching the latest release; they still said 1.0.0.

### Security

- Minimum TYPO3 version raised to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories.

## [1.2.2] - 2026-03-15

### Added

- Playwright browser test suite (`Tests/Browser/`) covering first-visit loading over a slow network, loading from cache, multiple fonts, and navigating back.

### Fixed

- Fonts that are already in the browser cache are applied immediately: the loader checks the Resource Timing entries for the stylesheet and switches it to `rel="stylesheet"` if it finished loading before the `onload` handler was attached. This replaces an intermediate fallback on the window `load` event.

## [1.2.1] - 2026-03-07

- Maintenance release (same code as 1.2.0).

## [1.2.0] - 2026-03-07

### Changed

- Font stylesheets are loaded with `<link rel="preload" as="style">` and switched to `rel="stylesheet"` by an `onload` handler, replacing the `media="print"` swap; the CSP nonce is now only set on the inline loader script.

## [1.1.1] - 2026-01-27

### Added

- Extension icon (`Resources/Public/Icons/Extension.svg`).

## [1.1.0] - 2025-12-24

### Added

- TYPO3 v14 support — `composer.json` accepts `^13.4 || ^14.0` and `ext_emconf.php` 13.4.0–14.4.99.

### Fixed

- The CSP nonce for the inline loader script is now consumed for the `script-src-elem` directive.

## [1.0.2] - 2025-12-07

### Fixed

- CSP nonce lookup uses TYPO3's `ConsumableNonce` request attribute (`consumeInline()`) instead of `ConsumableString`, so the inline loader script receives a valid nonce.

## [1.0.1] - 2024-11-14

### Fixed

- Fonts are now applied reliably even when the stylesheet finishes loading before the `load` listener is attached: stylesheets are loaded with `media="print"` and switched to `media="all"` once loaded, instead of a `preload` link.

## [1.0.0] - 2024-11-14

Initial release.

### Added

- `GoogleFontEventListener` (on `BeforeStylesheetsRenderingEvent`) that adds a `preconnect` to `fonts.gstatic.com` and loads each configured Google Font stylesheet asynchronously and non-blocking (preloaded, then switched to a stylesheet by a small inline script), with a CSP nonce when one is available.
- Site Set / static TypoScript template **Google Font** (`Configuration/Sets/GoogleFont`) with the `plugin.tx_msgooglefont.settings.fontSrc` list of Google Fonts stylesheet URLs.
- The listener does nothing when no frontend TypoScript is available (e.g. in the backend).

### Requirements

- PHP 8.2 or newer.
- TYPO3 13.4 LTS.

[1.2.3]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.2.3
[1.2.2]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.2.2
[1.2.1]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.2.1
[1.2.0]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.2.0
[1.1.1]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.1.1
[1.1.0]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.1.0
[1.0.2]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.0.2
[1.0.1]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-google-font/releases/tag/v1.0.0
