# Change Log

All notable changes to the `dcrypt` extension will be documented in this file.

## [v4.4.0]

- Add an OIDC-based publish workflow.

## [v4.2.3]

- Patch vulnerabilities in `brace-expansion`, `cross-spawn`, and `js-yaml` packages.

## [v4.2.2]

- No longer re-encrypts files not modified since last save.
- Follows VS Code save configuration instead of the hard-coded 1-second auto save.

## [v4.2.1]

- Patch vulnerabilities in `minimatch`, `flatted`, and `picomatch` packages.

## [v4.2.0]

- Adds `dcrypt.useGpgKey` to allow GPG key encryption using the `gpg` command available on the system.
- All public releases will now use **even** minor version numbers.

## [v4.1.2]

- Patch vulnerabilities in `glob` and `js-yaml` packages.

## [v4.1.1]

- Update icon.

## [v4.1.0]

- Add support for `.asc` files.

## [v4.0.0]

- Fourth Major Release
- BREAKING CHANGE: Only supports armored format for PGP files.

## [v3.0.0]

- Third Major Release
- BREAKING CHANGE: Supports OpenPGP encryption.
- Adds `dcrypt.askPasswordForFile` setting to choose between one password per session or one password per file.

## [v2.0.0]

- Second Major Release
- BREAKING CHANGE: Uses one password for the logged in user

## [v1.0.7]

- Set plaintext as the default language mode

## [v1.0.6]

- Set YAML as the default language mode

## [v1.0.5]

- Strengthen content security policy

## [v1.0.4]

- Update content security policy
- Inherit more styles from default theme

## [v1.0.3]

- Add back fixed webview disposal on password prompt
- Add meta tag in webview content for Content Security Policy
- Remove notification on save

## [v1.0.2]

- Remove webview disposal on canceling password prompt

## [v1.0.1]

- Added an icon and publisher details

## [v1.0.0]

- First Major Release
