# Description
A TOTP (Time-Based One-Time Password) Two-Factor Authentication Module for [codeigniter4/shield](https://github.com/codeigniter4/shield).

* Generates a scannable QR Code that contains an _otpauth:_ url compatible with Google Authenticator App ([Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en_US)/[iOS](https://apps.apple.com/us/app/google-authenticator/id388497605)) for account registration/activation
* Authenticates a 6-digit, SHA1, 30-second period TOTP for login
* Prevents reuse of an TOTP within its validation period

As stipulated [here](https://github.com/google/google-authenticator/wiki/Key-Uri-Format), the Google Authenticator implementation ignores: [Algorithm](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#algorithm), [Digits](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#digits), and [Period](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#period) parameters of the _otpauth:_ url.
# Config Values
## TOTP.issuer
```
Halberd
```
## TOTP.stylesheet
```
css/totp.css
```
## Auth.views
```
$views['action_totp'] = '\GrimPirate\Halberd\Views\totp_show';
```
## Auth.actions
```
$actions['register'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
$actions['login'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
```
# Supported Locales
* en (English)
* es (Español)