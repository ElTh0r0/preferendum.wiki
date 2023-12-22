You can turn on/off and configure all the available features (like admin interface) in `config/preferendum_features.php`.

## Options
### defaultLocale
Define the UI language - current available languages: en_US, de_DE\
_Default:_ 'defaultLocale' => 'en_US',

### defaultTimezone
Define the used timezone (e.g. UTC, Europe/Berlin, ...)\
_Default:_ 'defaultTimezone' => 'UTC',

### adminInterface
Turn on (true) / off (false) admin interface, which let you view, edit and delete any poll on your server via `http://yourdomain.org/preferendum/admin`. Additionally the admin interface provides a [user management](#usermanagement).

**Default credentials: admin/admin**

If you are enabling this feature, please change the password after the installation!\
_Default:_ 'adminInterface' => false,

### restrictPollCreation
Turn on (true) / off (false) that only 'admin' or 'polladmin' users can create polls. This feature can only be used, if 'adminInterface' is enabled, too!\
_Default:_ 'restrictPollCreation' => false,

### alwaysUseAdminLinks
Turn on (true) / off (false) to use admin links for ALL new polls automatically.\
_Default:_ 'alwaysUseAdminLinks' => true,

### opt_AdminLinks
If 'alwaysUseAdminLinks' is disabled, turn on (true) / off (false) admin link functionality optionally for each poll.\
_Default:_ 'opt_AdminLinks' => false,

### opt_AllowChangeEntry
Turn on (true) / off (false) that users can change their entry through a personal link. This feature can only be used, if 'alwaysUseAdminLinks' OR 'opt_AdminLinks' is enabled and used, too!\
_Default:_ 'opt_AllowChangeEntry' => true,

### alwaysAllowComments
Turn on (true) / off (false) to allow comments for ALL polls.\
_Default:_ 'alwaysAllowComments' => true,

### opt_Comments
If 'alwaysAllowComments' is disabled, turn on (true) / off (false) to allow comments optionally for each poll.\
_Default:_ 'opt_Comments' => false,

### opt_HidePollVotes
Add (optional) field to make votes only visible for admin. This feature can only be used, if 'alwaysUseAdminLinks' OR 'opt_AdminLinks' is enabled and used, too!\
_Default:_ 'opt_HidePollVotes' => false,

### opt_CollectUserinfo
Add (optional) field to store user contact information together with entry. Only admin can see the user info. This feature can only be used, if 'adminInterface' is enabled and if admin link is used for the poll!\
_Default:_ 'opt_CollectUserinfo' => false,

### opt_PollPassword
Add (optional) field to protect access to poll with a password.\
_Default:_ 'opt_PollPassword' => false,

### opt_SendEntryEmail
Send an email after new poll entry. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: "EmailTransport" has to be configured in `app_local.php` to be able to use it (see chapter [Email](#email) below)!\
_Default:_ 'opt_SendEntryEmail' => false,

### opt_SendEntryEmail
Send an email after new poll comment. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: "EmailTransport" has to be configured in `app_local.php` to be able to use it (see chapter [Email](#email) below)!\
_Default:_ 'opt_SendCommentEmail' => false,

### opt_SendPollCreationEmail
Send an email with poll links after poll creation. After enabling this feature, it can be dis-/enabled for each poll separately and receiver can be defined.\
Remark: "EmailTransport" has to be configured in `app_local.php` to be able to use it (see chapter [Email](#email) below)!\
_Default:_ 'opt_SendPollCreationEmail' => false,

### opt_PollExpirationAfter
Optionally lock poll automatically at a certain date (0 = disabled at all). Defined value will be used as default offset from today during poll creation, but date can be freely chosen by creator.\
_Default:_ 'opt_PollExpirationAfter' => 0,

### resultVisualization
Show vote result visualization. Current options:
* 'trend': Showing kind of trend visualization weighting 'yes' and 'maybe'
* 'simple': Just showing sum of 'yes' votes
* 'none': No result visualization

_Default:_ 'resultVisualization' => 'trend',

### exportCsv
Turn on (true) / off (false) that admin or polladmin can export & download the vote results as CSV.\
_Default:_ 'exportCsv' => false,

### maxPollOptions
Maximum number of options / dates per poll.\
_Default:_ 'maxPollOptions' => 30,

### datepickerFormat
Datepicker date format (e.g. 'yyyy-mm-dd' or 'dd.mm.yyyy').\
_Default:_ 'datepickerFormat' => 'yyyy-mm-dd',

### dateformatComments
Date format for viewing comments (e.g. 'Y-m-d h:i a' or 'd.m.Y H:i'). See: https://www.php.net/manual/en/datetime.format.php \
_Default:_ 'dateformatComments' => 'Y-m-d h:i a',

### deleteExpiredPollsAfter
Lifespan (in days) of expired polls (0 = disabled at all) - see chapter [Cronjob](#cronjob) below!\
_Default:_ 'deleteExpiredPollsAfter' => 0,

### deleteInactivePollsAfter
Lifespan (in days) of inactive polls (0 = disabled at all) - see chapter [Cronjob](#cronjob) below!\
_Default:_ 'deleteInactivePollsAfter' => 0,

### headerLogo
Header Logo (set to true if you want to show header logo, false otherwise)\
_Default:_ 'headerLogo' => true,

### footerLink
Footer Text and Link. Insert false if you want to remove the GitHub footer link. Hot tipp of the week: Consider being nice and leaving it there!\
_Default:_ 'footerLink' => true,

## Email
If 'opt_SendEntryEmail', 'opt_SendCommentEmail' or 'opt_SendPollCreationEmail' are enabled, "EmailTransport" has to be configured in `app_local.php` to be able to let the server send an email. See CakePHP documentation as well: https://book.cakephp.org/4/en/core-libraries/email.html#configuring-transports

```php
    'EmailTransport' => [
        'default' => [
            // Use 'Smtp' (together with host, username, password) or 'Mail' (using PHP mail() function)
            'className' => 'Smtp',
            'host' => 'smtp.example.de',
            'port' => 25,
            'username' => 'webmaster@example.de',
            'password' => 'myfancypassword',
            'client' => null,
            'tls' => true,
            'url' => env('EMAIL_TRANSPORT_DEFAULT_URL', null),
        ],
    ],

    'Email' => [
        'default' => [
            'from' => 'webmaster@example.de',
        ],
    ],
```

## Cronjob
If 'deleteInactivePollsAfter' or 'deleteExpiredPollsAfter' are enabled with a value > 0, **inactive** polls (*inactive* as in: no new answers and comments) or **expired** polls can be automatically deleted. PREFERendum comes with a cleanup function that you can set up to be executed periodically via a cronjob, e.g.

`0 0 1 * * /usr/bin/php /var/www/html/preferendum/polls/cleanup`

The cleanup script will then delete all inactive/expired polls that became too old.

If cronjob cannot be used, one can manually delete inactive/expired polls through the admin interface.