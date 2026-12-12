# Marty Authenticator

Marty Authenticator is an Android and iOS wallet and authenticator for the Marty
Identity Platform. It builds on [privacyIDEA pi-authenticator](https://github.com/privacyidea/pi-authenticator)
and supports both one-time passwords and OpenID for Verifiable Credentials workflows.

- [Releases](https://github.com/ElevenID/marty-authenticator/releases) provide signed-source evidence and Android installers when release signing is enabled.
- [Deep linking](docs/integrations/DEEP_LINKING.md) covers credential offers, presentation requests, and token imports.
- [Development checks](docs/development-checks.md) describe the build and test requirements.

## Repository navigation

| Area | Location |
| --- | --- |
| Guides and project notes | [Documentation index](docs/README.md) |
| Flutter application | [lib/](lib/) |
| Native Rust integration | [rust/](rust/) |
| Tests and current coverage requirements | [test/](test/) · [Development checks](docs/development-checks.md) |
| Platform projects | [android/](android/) · [ios/](ios/) · [macos/](macos/) · [web/](web/) |
| Developer tooling and workspace | [scripts/](scripts/) · [Docker development ownership](docker/README.md) |

## Supported workflows

- HOTP and TOTP use SHA-1, SHA-256, or SHA-512. TOTP supports 30- and 60-second periods. Token QR codes use the [Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format).
- privacyIDEA supports push authentication, with or without Firebase.
- OpenID for Verifiable Credentials uses deep links for credential offers and presentation requests.

Open Badges support requires **Open Badges 3.0**. The wallet no longer presents
OB2 assertions as verifiable credentials or exposes OB2 issuance/verification
adapters. Ask the issuer to reissue legacy badges as OB3; changing their type or
context does not migrate their signatures. Stored legacy records are preserved
but excluded from the supported credential list with a reissuance notice.

Nearby mDL presentation is currently unavailable. The enrollment card does not
start a mock BLE exchange. Issuer-trust checks in the Flutter bridge report
unavailability until an authoritative IACA trust-anchor provider is configured;
an empty registry is not a credential trust verdict. QR parsing alone does not
establish issuer trust or credential compatibility. Offers with unknown
compatibility remain available for explicit review and native acceptance.

See the [privacyIDEA Authentication Server](https://github.com/privacyidea/privacyidea) for OTP and push enrollment.

## Enrollment goals

- provide a more secure way of enrollment as
  specified in our
  [smartphone concept](https://github.com/privacyidea/privacyidea/wiki/concept%3A-SmartphoneApp) as well as the [pushtoken](https://github.com/privacyidea/privacyidea/wiki/concept%3A-PushToken) with support for user-configured firebase projects

## Development

For native wallet integration owners and adapter guidance, see
[SpruceID integration](docs/spruceid-integration.md).

We use the [Flutter](https://flutter.dev/) framework for developing our application. This enables us to use a single code base for both Android and iOS, for development itself we use [Android Studio](https://developer.android.com/studio) with the official [Flutter plugin](https://github.com/flutter/flutter-intellij).

The app can be built for Android by running `flutter build apk [--release | --debug]` at the root of the project. Building an iOS IPA requires Apple tooling and signing credentials.
For testing purposes the application can be run in release mode by running `flutter run --release`.

Tagged OSS releases always publish an attested source archive, SBOM, and
checksums. Android APK/AAB installers are added only when the protected release
environment enables `ENABLE_ANDROID_RELEASE_SIGNING` and supplies the Android
keystore secrets. The project does not publish an iOS installer and does not
require Apple release-signing credentials.

For serializing the model of this application (i.e., the tokens) we use generated files. If the model was changed, run the script `update_serialization.sh` to update the generated files.

Building a version of the app prior to `v4.0.0` requires an old version of flutter, this can be done by, e.g., `git checkout tags/1.22.6`.

## Tests

Tests are located under `test`. These can be run from within Android Studio, if the necessary plugins are installed or directly by running `flutter test` at the root of the project. For additional information please view the official [Flutter documentation](https://flutter.dev/docs/testing).

Device integration testing remains unfinished; see the
[development checks and coverage requirements](docs/development-checks.md).

## Contributing

If you want to contribute to this repository you can view the current todos under the issues tab. Ideas and pull requests are much welcome.

For setting up the development environment please visit the official [get started guide](https://flutter.dev/docs/get-started/install).

## Translations

If you want to help making this app more accessible for others you can translate this app into your native language.

Two files must be translated for this:

The first one is `pi-authenticator/lib/l10n/app_en.arb` that contains the (default) english translation. For translating the file to french for example, this file must be copied and the suffix must be changed accordingly:`app_fr.arb`. The file contains translations in the form:

```
"otpValueCopiedMessage": "Password \"{otpValue}\" copied to clipboard.",
  "@otpValueCopiedMessage": {
    "description": "Tells the user that the otp value was copied to the clipboard.",
    "type": "text",
    "placeholders": {
      "otpValue": {
        "example": "055374"
      }
    }
  }
```

where the part `Password \"{otpValue}\" copied to clipboard.` must be translated. Special signs such as `\"` and parameters such as `{otpValue}` must not be changed but can be rearanged to fit the translation.

The second file that must be translated is `pi-authenticator/res/guide/GUIDE_en.md`, which must also be copied and the suffix must also be changed, e.g., to `GUIDE_fr.md`. Words that reference the app, such as `Settings`, should be changed in accordance. For links, e.g., `![Manually polling by swiping down](resource:res/gif/help_manual_poll.gif)`, only the text part must be changed. In this case `Manually polling by swiping down`.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0-only).

Developer tooling: [checks and setup](docs/development-checks.md).
The retired Python prototype's [unfinished issuer integration requirements](docs/python-issuer-integration.md) remain open.
