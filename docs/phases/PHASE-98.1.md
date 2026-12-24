# Phase 98.1 — Composer security updates, and three tests that expired

*A hotfix to the released application (v1.47.5). It is not a phase in the
ROADMAP and does not change which phase is in progress.*

`composer audit` reported 40 advisories across 10 of the packages `master`
locked on 24 December 2026, several of them high severity. The one nearest to
Renovo is in `slim/slim`: an XML request body can cause a denial of service
through entity expansion, and `config/middleware.php` turns body parsing on.
Whether it can be reached in Renovo was not tested. The only visible change is
a few icons that Lucide redrew, such as the link and send icons.

The fix is [#196](https://github.com/gwpreston16/Renovo/pull/196). The release
also carries the Dependabot updates merged since v1.47.5:
[#186](https://github.com/gwpreston16/Renovo/pull/186) and
[#197](https://github.com/gwpreston16/Renovo/pull/197) (Composer),
[#188](https://github.com/gwpreston16/Renovo/pull/188) and
[#195](https://github.com/gwpreston16/Renovo/pull/195) (npm).

## Cause

- **Advisories:** published against versions already locked, most of them in
  December 2026.
- **Red CI since 1 December:** three tests in `ApiChargesTest` and
  `SplitVisibilityTest` used `2026-12-01` as a date still to come. Once it had
  passed, the catch-up recorded charges they did not expect, so no pull
  request could go green.

## The fix

Ten packages move within their existing constraints, so only `composer.lock`
changes: `slim/slim`, `slim/psr7`, `twig/twig`, `symfony/mailer`,
`symfony/mime`, `symfony/serializer`, `cakephp/database`,
`web-auth/webauthn-lib`, `spomky-labs/pki-framework` and
`spomky-labs/cbor-php`. The charges helper creates its row 30 days ahead, and
the split test asks for overdue rows at its frozen date.

## Out of scope

- Other tests that name `2026-12-01`. They pass after that date.
- Moving any package past its constraint in `composer.json`.

## Done when

- `composer audit --locked` and `npm audit` report nothing.
- phpunit (PostgreSQL, MySQL and the flag-off leg), phpcs and phpstan are
  green.
- No migration.
