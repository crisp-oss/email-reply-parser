Changelog
=========

## v3.0.2

- Detect "Original Message" separators in German, French, Portuguese, Italian, Dutch, Swedish, Norwegian, Polish, Czech and Russian, by @Claniel.
- Fix an error thrown on emails only holding such a separator line, by @Claniel.
- Do not read a `From:` or `Von:` line with pipes as a quote header, by @subhashhhhhh.

## v3.0.1

- Fix quadratic backtracking in signature regexes (e.g. `Von ` followed by many spaces).
- Stress signature regexes with hostile inputs in tests.

## v3.0.0

- Drop re2: all regexes are now ReDoS-safe on native `RegExp`.
- Add 340+ test cases from other reply parsers.
- Detect more quote headers (Outlook, Gmail, Apple Mail) in more languages.

## v2.3.9

- Pin re2 peer dependency to 1.x.

## v2.3.8

- Drop Node 20 support (incompatible with re2 native build).

## v2.3.7

- Remove underscore dependency from tests.

## v2.3.6

- Use standard Crisp linter

## v2.3.5

- Fix error with require.

## v2.3.4

- New regex added by @ThriceGood to support Outlook answers in German.

## v2.3.3

- Export all files as ESM.

## v2.3.1

- Deprecate legacy versions of Node pre Node 20 (not supporting ESM).

## v2.3.0

- Refactor package using Typescript and eslint.

## v2.2.1

- Additional unit tests.

## v2.2.0

- Switch back to previous parsing method as used pre v1.9.4.

## v2.1.0

- Update re2 (for Node 24).
- Migrate to NPM OIDC tokens.
- Add regex for Russian.

## v2.0.1

- Adjust email replies to better handle >.

## v2.0.0

- Split quotes from answers.

## v1.9.4

- Add Italian signature support.

## v1.9.3

- Avoid false positives.

## v1.9.2

- Add Dutch signature regex "Verstuurd vanaf".

## v1.9.1

- Minor improvements.

## v1.9.0

- Make re2 an optional peer dependency.

## v1.8.2

- New test case.

## v1.8.1

- Fix quotes with 11 dashes.

## v1.8.0

- Handle new case for emails sent from Outlook on iOS in French.
- Added German version of From: NAME <EMAIL>.

## v1.7.1

- Fix Fragment.isEmpty().
- Don't override the functions in the constructor.

## v1.7.0

- Bug fixes.

## v1.6.1

- Fix original message test case.

## v1.6.0

- Minor improvements.

## v1.5.4

- Add NPM publish provenance.

## v1.5.3

- Minor improvements.

## v1.5.2

- Test on Node 18 + 20.
- Improve npm publish security.

## v1.4.2

- Add build workflow.
- Normalize test workflow.
- Add missing LICENSE.
- Pull out incompatible Node 8 and lower, due to re2.

## v1.4.0

- Bump test matrix.

## v1.3.2

- Handle new case.

## v1.3.1

- New cases.
- Execute Regexes using Re2.
- Fix backtracking issues.
- Move all regexes to a singleton.
