# TOTP.issuer
```
Halberd
```
# TOTP.stylesheet
```
css/totp.css
```
# Auth.views
```
$views['action_totp'] = '\GrimPirate\Halberd\Views\totp_show';
```
# Auth.actions
```
$actions['register'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
$actions['login'] = '\GrimPirate\Halberd\Authentication\Actions\TOTPActivator';
```