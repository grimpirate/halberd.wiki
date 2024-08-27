# halberd:ini &lt;issuer&gt; &lt;css&gt;
**INITIALIZES** the configuration parameters for Halberd. This is provided as a convenience so the user doesn't have to edit multiple files or write extra code.
## TOTP.issuer
**CREATES** a new _setting('TOTP.issuer')_ in the database. On authenticator apps this value is used to identify the One-Time Password in the following format:
```
ISSUER:username
```
## TOTP.stylesheet
**CREATES** a new _setting('TOTP.stylesheet')_ in the database. This specifies the relative URL for the CSS file that should be located somewhere in the _public_ folder of the application. The default value is:
```
css/totp.css
```
## Auth.views
**COPIES** the current value of _setting(Auth.views)_ and appends:
```
$views['action_totp'] = '\GrimPirate\Halberd\Views\totp_show';
```
## Auth.actions
**OVERWRITES** the current value of _setting(Auth.actions)_ to:
```
$actions['register'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
$actions['login'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
```
# halberd:totp &lt;id&gt;
**OVERWRITES** a user's current _totp_2fa_ authentication identity with a new secret. There may be instances (related to security) where a user needs to regenerate the One-Time Password secret. The _run_ method could also be used within the framework to provide an administrative function to users where they could execute this feature themselves.