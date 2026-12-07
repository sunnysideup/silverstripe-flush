# Breaking changes: 5 -> main

Compared: `5` (dee8c34) -> `main` (d9d2a13), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6.3.10 or newer; support for framework 4 and 5 is dropped.

## Breaking changes

### Composer

- `composer.json`: `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.3.10`. Sites on Silverstripe 4 or 5 can no longer install this branch. Upgrade the project to framework 6.3.10+ (and its required PHP version) first.

### PHP

- `declare(strict_types=1)` was added to `_config.php` and `src/FlushNowImplementor.php`. Callers in the same file are unaffected, but this is a file-level setting. (unconfirmed impact: only code inside those files is affected, so most likely nothing breaks.)
