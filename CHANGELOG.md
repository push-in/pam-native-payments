# Changelog

## Unreleased

- `PaymentSheet` no longer opens the sheet again on every render of the screen. Its request
  id was random for each `PaymentSheet::make()`, and Android and iOS present the sheet whenever
  the id changes, so any state change while the sheet was open (a spinner, a timer) presented
  it again or failed with a missing presenting controller. The id now comes from the client
  secret, hashed, so it stays the same across renders of the same intent.
- New `PaymentSheet::attempt(string|int $key)`: a new key opens the sheet again for the same
  intent, for a retry after a failure or a cancellation. **For users:** an app that relied on
  a re-render to open the sheet again must now pass a new attempt key.
- README: restricted (`rk_`) keys are rejected like secret keys; the production rules no
  longer suggest them.

## 0.2.2 - 2026-12-14

- Android: the plugin requires `androidx.graphics:graphics-path` 1.1.0. Stripe's Compose UI
  (`stripe-android` 23.13.1, and 24.1.0 too) still brings 1.0.1, whose
  `libandroidx.graphics.path.so` ends its RELRO segment off a 16 KB boundary, so
  `pam mobile build` warned about RELRO on 16 KB page devices for every app with this plugin.
  The 1.1.0 library passes the check. Nothing changes in the plugin's API or behaviour.

## 0.2.1 - 2026-12-08

- Installs with PAM Native 1.x: `pushinbr/pam-native` accepts `^0.8 || ^0.9 || ^0.10 || ^1.0`,
  and the plugin manifest accepts cores below 2.0.0. No code change since 0.2.0.

## 0.2.0 - 2026-08-23

- Supports PAM Native 0.8 on PHP 8.5.

## 0.1.0 - 2026-08-01

- Initial public release of the documented PAM Native package contract.
- Add bounded input validation, sequential integer protocol enums, automated
  package tests, and PHP 8.4/8.5 continuous integration.

