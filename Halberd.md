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
Halberd
```
## TOTP.stylesheet
```
css/totp.css
```
## TOTP.secretKeyLength
```
16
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
# Spark Commands
## halberd:ini &lt;issuer&gt; &lt;css&gt;
**INITIALIZES** the configuration parameters for Halberd. This is provided as a convenience so the user doesn't have to edit multiple files or write extra code. It specifically does four things:
1. **CREATES** a new _setting('TOTP.issuer')_ in the database. On authenticator apps this value is used to identify the One-Time Password in the following format: _ISSUER:username/email_. The **DEFAULT** value is: _Halberd_.
2. **CREATES** a new _setting('TOTP.stylesheet')_ in the database. This specifies the relative URL for the CSS file that should be located somewhere in the _public_ folder of the application. The **DEFAULT** value is: _css/totp.css_.
3. **COPIES** the current value of _setting(Auth.views)_ and appends the form view.
4. **OVERWRITES** the current value of the _setting(Auth.actions)_ register/login actions.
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