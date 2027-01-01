<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
  <img src=".github/assets/banner-light.svg" width="880" alt="pam-native-payments: Stripe PaymentSheet checkout for PAM Native, without raw card data in PHP.">
</picture>

**Native checkout surfaces with PCI-conscious application boundaries.**<br>
Present Stripe PaymentSheet and receive typed outcomes without handling raw card data in PHP.

[![Packagist](https://img.shields.io/packagist/v/pushinbr/pam-native-payments?label=packagist&color=f53003)](https://packagist.org/packages/pushinbr/pam-native-payments)
[![Latest release](https://img.shields.io/github/v/release/push-in/pam-native-payments?label=release&color=e3a008)](https://github.com/push-in/pam-native-payments/releases/latest)
![PHP 8.5](https://img.shields.io/badge/php-8.5-777bb4)
[![CI](https://img.shields.io/github/actions/workflow/status/push-in/pam-native-payments/ci.yml?branch=main&label=ci)](https://github.com/push-in/pam-native-payments/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/push-in/pam-native-payments?color=1f6feb)](LICENSE)

[Install](#install) · [Quick example](#quick-example) · [Platforms](#platform-support) · [Production](#production-rules) · [Docs](#docs) · [Issues](https://github.com/push-in/pam-native-payments/issues)

</div>

<a id="install"></a>
## <picture><img src=".github/assets/icons/terminal.svg" width="22" height="22" alt=""></picture> Install

Inside a PAM Native project, add only this capability:

```sh
pam composer require pushinbr/pam-native-payments
pam doctor --fix
```

New to PAM? Create a project with `pam init my-app --template native` (see the [PAM Native overview](https://pamphp.com/native/overview/)), then come back here. Composer owns the manifest and the lockfile; `pam composer` runs it on PAM's verified PHP runtime.

<a id="quick-example"></a>
## <picture><img src=".github/assets/icons/code.svg" width="22" height="22" alt=""></picture> Quick example

```php
<?php

declare(strict_types=1);

use Pam\Native\Payments\PaymentResult;
use Pam\Native\Payments\PaymentSheet;

// Your server creates the PaymentIntent; the app receives only the
// publishable key and the short-lived client secret.
$sheet = PaymentSheet::make($publishableKey, $paymentIntentClientSecret, 'Acme')
    ->returnUrl('acme://stripe-redirect')
    ->onResult(function (PaymentResult $result, string $message): void {
        // PaymentResult::Completed, Cancelled or Failed: update the screen
    });
```

Stripe PaymentSheet with native payment methods, wallets and SCA/3DS flows. `PaymentSheet::make()` accepts only a `pk_` publishable key and a PaymentIntent or SetupIntent client secret; Stripe secret (`sk_`) and restricted (`rk_`) keys are rejected by the PHP API. Always fulfill orders from verified server-side Stripe webhooks, never from the client completion callback.

### When the sheet opens

The sheet opens when the element first renders, once per intent. Rendering the same `PaymentSheet::make()` again, as every state change of the screen does, keeps the open sheet as it is; a new client secret opens a new sheet. To open the sheet again for the same intent (Stripe allows another attempt after a failure or a cancellation), give the attempt a key it has not had yet:

```php
$sheet = PaymentSheet::make($publishableKey, $paymentIntentClientSecret, 'Acme')
    ->attempt($attempt) // from the screen's state, +1 when the user taps "Pay" again
    ->onResult(function (PaymentResult $result, string $message): void {
        // ...
    });
```

The same key keeps the current request, so the counter belongs in the screen's state, not in the render. Keys are strings or integers of up to 128 bytes; `1` and `'1'` are the same key. An element removed from the screen and rendered again later is a new native view, and it opens the sheet again.

<a id="platform-support"></a>
## <picture><img src=".github/assets/icons/grid.svg" width="22" height="22" alt=""></picture> Platform support

| Platform | Support | Notes |
| --- | --- | --- |
| Android | API 26+ | Stripe Android SDK 23.13.1 |
| iOS | 15.0+ | Stripe iOS SDK 26.0.0 (StripePaymentSheet) |
| PAM Native | 0.8.0 to < 2.0.0 | From `pam-native.plugin.json`; PHP 8.5+ |

<a id="requirements"></a>
## <picture><img src=".github/assets/icons/shield.svg" width="22" height="22" alt=""></picture> Requirements

The plugin declares no Android permissions and no iOS usage descriptions. You need a Stripe account, a server that creates PaymentIntents (or SetupIntents) and verifies webhooks, and the platform merchant configuration for wallets.

Platform SDKs, credentials, entitlements, physical hardware and store configuration remain application responsibilities.

<a id="what-you-can-build"></a>
## <picture><img src=".github/assets/icons/sparkle.svg" width="22" height="22" alt=""></picture> What you can build

- One-time commerce checkout
- Saved payment-method flows
- Marketplace and service payments

| | |
| --- | --- |
| **Native path** | Stripe Android SDK · Stripe iOS SDK |
| **Application model** | Composer package + generated native integration |
| **Design rule** | Independent module; no feed, vertical or application template bundled |

<a id="api-guide"></a>
## <picture><img src=".github/assets/icons/code.svg" width="22" height="22" alt=""></picture> API guide

| API | Responsibility |
| --- | --- |
| `PaymentSheet` | Configure and render Stripe's native PaymentSheet; `attempt()` opens it again for the same intent. |
| `PaymentResult` | Handle completed, cancelled and failed outcomes as typed values. |

All coded states, kinds and variants are sequential integer-backed enums. Use enum cases in application code; do not depend on raw wire numbers.

<a id="production-rules"></a>
## <picture><img src=".github/assets/icons/shield.svg" width="22" height="22" alt=""></picture> Production rules

- Create PaymentIntents and ephemeral secrets only on your server.
- Fulfill orders only after verified server-side webhooks.
- Embed only the publishable key (`pk_live_` or `pk_test_`); never embed secret or restricted keys.
- Run `pam doctor`, `pam test` and a signed release build on every supported platform.
- Exercise denial, cancellation, backgrounding, process restart and offline behavior before release.

Security vulnerabilities should be reported through the repository security policy or GitHub private vulnerability reporting, not a public issue.

<a id="troubleshooting"></a>
## <picture><img src=".github/assets/icons/terminal.svg" width="22" height="22" alt=""></picture> Troubleshooting

- **The sheet does not open:** verify the publishable key, client secret and active presentation context.
- **Wallets are missing:** complete the platform merchant configuration.
- **Client reports success but entitlement is absent:** inspect the verified webhook flow.
- **Native integration is stale:** run `pam doctor --fix`, rebuild the native host and inspect the first reported diagnostic.

<a id="docs"></a>
## <picture><img src=".github/assets/icons/book.svg" width="22" height="22" alt=""></picture> Docs

- [PAM Native overview](https://pamphp.com/native/overview/)
- [Plugin and native capability model](https://pamphp.com/native/plugins/)
- [PAM introduction](https://pamphp.com/introduction/)
- [Changelog](CHANGELOG.md)
- [Report an issue](https://github.com/push-in/pam-native-payments/issues)

<a id="pam-ecosystem"></a>
## <picture><img src=".github/assets/icons/plug.svg" width="22" height="22" alt=""></picture> Part of the PAM ecosystem

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/pam-wordmark-dark.svg">
  <img src=".github/assets/pam-wordmark-light.svg" height="56" alt="PAM">
</picture></p>

PAM runs PHP natively on servers, desktops and phones. This repository is one piece of it.

| [**PAM**](https://github.com/push-in/pam) | [**PAM Desktop**](https://github.com/push-in/pam-desktop) | [**PAM Native**](https://github.com/push-in/pam-native) | [**Ecosystem**](https://github.com/push-in/pam#ecosystem) |
| --- | --- | --- | --- |
| the runtime and CLI | native desktop apps in PHP | native Android and iOS apps in PHP | every official package and plugin |

<sub>Docs: [pamphp.com](https://pamphp.com/introduction/) · [Issues](https://github.com/push-in/pam-native-payments/issues)</sub>

<p align="center"><sub><a href="LICENSE">Apache License 2.0</a> · Made in Brazil by Pushin</sub></p>
