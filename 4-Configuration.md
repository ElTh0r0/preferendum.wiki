You can turn on/off and configure all the available features (like admin interface) in `config/preferendum_features.php`.

## Main options
### defaultLocale
Define the UI language - current available languages: 'en_US', 'de_DE', 'ru'\
If you want to support PREFERendum by adding new translations, please see chapter [Help translating](5-Customization#help-translating).\
_Default:_ `'defaultLocale' => 'en_US',`

### defaultTimezone
Define the used timezone (e.g. 'UTC', 'Europe/Berlin', ...)\
_Default:_ `'defaultTimezone' => 'UTC',`

### datepickerFormat
Datepicker date format (e.g. 'yyyy-mm-dd' or 'dd.mm.yyyy').\
_Default:_ `'datepickerFormat' => 'yyyy-mm-dd',`

### dateformatComments
Date format for viewing comments (e.g. 'Y-m-d h:i a' or 'd.m.Y H:i'). See: https://www.php.net/manual/en/datetime.format.php \
_Default:_ `'dateformatComments' => 'Y-m-d h:i a',`

### adminInterface
Turn on (true) / off (false) admin interface, which let you view, edit and delete any poll as well as managing backend users. See chapter [admin interface](6-Admin-interface) for more information.\
_Default:_ `'adminInterface' => false,`

### sendBackendUserPwReset
Added with **v0.6.0** - Turn on (true) / off (false) that backend users can request password reset by email. This feature can only be used, if [adminInterface] is enabled, too!\
Remark: 'EmailTransport' has to be configured in `config/app_local.php` to be able to use it (see chapter [Email setup](4.1-Email-setup))!\
_Default:_ `'sendBackendUserPwReset' => false,`

### restrictPollCreation
Turn on (true) / off (false) that only 'admin' or 'polladmin' users can create polls. This feature can only be used, if [adminInterface](#admininterface) is enabled, too!\
_Default:_ `'restrictPollCreation' => false,`

### alwaysUseAdminLinks
Turn on (true) / off (false) to use admin links for ALL new polls automatically.\
_Default:_ `'alwaysUseAdminLinks' => true,`

### alwaysAllowComments
Turn on (true) / off (false) to allow comments for ALL polls.\
_Default:_ `'alwaysAllowComments' => true,`

### resultVisualization
Show vote result visualization. Current options:
* 'trend': Showing kind of trend visualization weighting 'yes' and 'maybe'
* 'simple': Just showing sum of 'yes' votes
* 'none': No result visualization

_Default:_ `'resultVisualization' => 'trend',`

### exportCsv
Turn on (true) / off (false) that 'admin' or 'polladmin' can export & download the vote results as CSV.\
_Default:_ `'exportCsv' => false,`

## Optional feature to en-/disable for each poll
### opt_AdminLinks
If [alwaysUseAdminLinks](#alwaysuseadminlinks) is disabled, turn on (true) / off (false) admin link functionality optionally for each poll.\
_Default:_ `'opt_AdminLinks' => false,`

### opt_AllowChangeEntry
Turn on (true) / off (false) that users can change their entry through a personal link. This feature can only be used, if [alwaysUseAdminLinks](#alwaysuseadminlinks) OR [opt_AdminLinks](#opt_adminlinks) is enabled and used, too!\
_Default:_ `'opt_AllowChangeEntry' => true,`

### opt_SendChangeEntryLink
Added with **v0.6.0** - Turn on (true) / off (false) that users can send themselves their edit link by email. This feature can only be used, if [opt_AllowChangeEntry](#opt_AllowChangeEntry) is used.\
Remark: 'EmailTransport' has to be configured in `config/app_local.php` to be able to use it (see chapter [Email setup](4.1-Email-setup))!\
_Default:_ `'opt_SendChangeEntryLink' => false,`

### opt_Comments
If [alwaysAllowComments](#alwaysallowcomments) is disabled, turn on (true) / off (false) to allow comments optionally for each poll.\
_Default:_ `'opt_Comments' => false,`

### opt_HidePollVotes
Add (optional) field to make votes only visible for admin. This feature can only be used, if [alwaysUseAdminLinks](#alwaysuseadminlinks) OR [opt_AdminLinks](#opt_adminlinks) is enabled and used, too!\
_Default:_ `'opt_HidePollVotes' => false,`

### opt_CollectUserinfo
Add (optional) field to store user contact information together with entry. Only admin can see the user info. This feature can only be used, if [adminInterface](#admininterface) is enabled and if admin link is used for the poll!\
_Default:_ `'opt_CollectUserinfo' => false,`

### opt_AnonymousVotes
Add (optional) field to make a poll with anonymous votes (no user name stored/shown)\
_Default:_ `'opt_AnonymousVotes' => false,`

### opt_PollPassword
Add (optional) field to protect access to poll with a password.\
_Default:_ `'opt_PollPassword' => false,`

### opt_SendEntryEmail
Send an email after new poll entry. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: 'EmailTransport' has to be configured in `config/app_local.php` to be able to use it (see chapter [Email setup](4.1-Email-setup))!\
_Default:_ `'opt_SendEntryEmail' => false,`

### opt_SendCommentEmail
Send an email after new poll comment. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: 'EmailTransport' has to be configured in `config/app_local.php` to be able to use it (see chapter [Email setup](4.1-Email-setup))!\
_Default:_ `'opt_SendCommentEmail' => false,`

### opt_SendPollCreationEmail
Send an email with poll links after poll creation. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: 'EmailTransport' has to be configured in `config/app_local.php` to be able to use it (see chapter [Email setup](4.1-Email-setup))!\
_Default:_ `'opt_SendPollCreationEmail' => false,`

### opt_PollExpirationAfter
Optionally lock poll automatically at a certain date (0 = disabled at all). Defined value will be used as default offset from today during poll creation, but date can be freely chosen by creator.\
_Default:_ `'opt_PollExpirationAfter' => 0,`

### opt_MaxEntriesPerOption
Added with **v0.7.0** - Optionally define maximum number of entries per option.\
_Default:_ `'opt_MaxEntriesPerOption' => false,`

## Misc
### altchaBotProtection
Added with **v0.10.0** - Turn on(true)/off(false) bot protection using [Altcha](https://altcha.org/) captcha, a privacy-first alternative to reCAPTCHA. It is used when adding a new poll, entry or comment and when requesting a new password.\
If turned on, and you want to use the local shipped Altcha js file, please see the 'Altcha\jsUrl' in `config/app_local.php`\
_Default:_ `'altchaBotProtection' => false,`

### bruteForceProtection
Added with **v0.10.0** - Turn on(true)/off(false) brute force protection\
If turned on, and you want to adjust the number of retries/time window see the 'RateLimitMiddleware' entries in `src/Application.php`\
_Default:_ `'bruteForceProtection' => false,`

### deleteExpiredPollsAfter
Lifespan (in days) of expired polls (0 = disabled at all) - [Cronjob](4.2-Cronjob) required!\
_Default:_ `'deleteExpiredPollsAfter' => 0,`

### deleteInactivePollsAfter
Lifespan (in days) of inactive polls (0 = disabled at all) - [Cronjob](4.2-Cronjob) required!\
_Default:_ `'deleteInactivePollsAfter' => 0,`

### maxPollOptions
Maximum number of options / dates per poll.\
_Default:_ `'maxPollOptions' => 30,`

### defaultTheme
Added with **v0.8.1** - Select default theme ('light' or 'dark'). For more information see [color customization](5-Customization#colors).\
_Default:_ `'defaultTheme' => light',`

### toggleTheme
Added with **v0.6.0** - Enable switching between a light and a dark theme. For more information see [color customization](5-Customization#colors).\
_Default:_ `'toggleTheme' => true,`

### headerLogo
Header Logo (set to true if you want to show header logo, false otherwise)\
_Default:_ `'headerLogo' => true,`

### footerLink
Footer Text and Link. Insert false if you want to remove the Codeberg footer link. Hot tipp of the week: Consider being nice and leaving it there!\
_Default:_ `'footerLink' => true,`