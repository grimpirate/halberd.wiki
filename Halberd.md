# Introduction
A TOTP (Time-Based One-Time Password) Two-Factor Authentication Module for [codeigniter4/shield](https://github.com/codeigniter4/shield).

* Generates a 16 byte secret key
* Generates a scannable QR Code that contains an _otpauth:_ URL compatible with Google Authenticator App ([Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en_US)/[iOS](https://apps.apple.com/us/app/google-authenticator/id388497605)) for account registration/activation
* Authenticates a 6-digit, SHA1, 30-second period TOTP for login
* Prevents reuse of an TOTP within its validation period

As stipulated [here](https://github.com/google/google-authenticator/wiki/Key-Uri-Format), the Google Authenticator implementation ignores: [Algorithm](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#algorithm), [Digits](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#digits), and [Period](https://github.com/google/google-authenticator/wiki/Key-Uri-Format#period) parameters of the _otpauth:_ url.
# Config Values
## TOTP.issuer
```
'Halberd'
```
## TOTP.stylesheet
```
'css/totp.css'
```
## TOTP.secretKeyLength
```
16
```
# Spark Commands
## halberd:ini
**INITIALIZES** the configuration parameters for Halberd. This is provided as a convenience so the user doesn't have to edit multiple files or write extra code. Does the following:
1. Copies TOTP.php into app/Config
2. Copies totp.css into public/css
3. Modifies app/Config/Auth.php with Halberd configuration parameters
## halberd:totp &lt;id&gt;
**OVERWRITES** a user's current _totp_2fa_ authentication identity with a new secret. There may be instances (related to security) where a user needs to regenerate the One-Time Password secret. The user's account will be deactivated so that on subsequent login they can rescan the new QR Code into their authenticator app.
# Services
## Halberd
```
service('halberd')->generateSecretKey(); // Returns a string with the 16 byte secret key
service('halberd')->verifyKeyNewer($secretKey, $sixDigitCode, $unixTimestamp); // Tests a 6-digit code against the verification period
service('halberd')->svg($path); // Returns an QR Code in SVG format from the totp_2fa identity
service('halberd')->qrcode($issuer, $username, $secretKey); // Returns the SVG path data for an otpauth: URL QR Code
service('halberd')->regenerateIdentity($userId); // Regenerates a specific user's totp_2fa identity
```
# Supported Locales
* en (English)
* es (Español)