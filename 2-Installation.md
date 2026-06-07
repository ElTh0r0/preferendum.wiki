1. Create an empty MariaDB/MySql/PostgreSQL database on your server, note down the DB host address, user name and password
1. Install option `#1`:
   1. Download the latest PREFERendum release archive **preferendum_vX.X.X.zip** from [releases](https://codeberg.org/ElTh0r0/preferendum/releases)
   1. Extract the contents of the archive into a new directory (e.g. 'preferendum' on your computer)
   1. Take care of proper folder permissions, see [CakePHP permissions](https://book.cakephp.org/5/en/installation.html#permissions)
   1. Copy `config/app_local.example.php` and rename it to `config/app_local.php`.
   1. Proceed with **4.**
1. Install option `#2`:
   1. Download **source code** from latest release
   1. Download [Composer](https://getcomposer.org/download/)
   1. Run `composer install --no-dev`. The install command will download all needed dependencies.
   1. Proceed with **4.**
1. In `config/app_local.php` change the following entries:
   1. App\fullBaseUrl: Set base URL to use for absolute links (e.g. `https://yourdomain.com`)
   1. Datasources\Default: Set host, driver ('**Mysql**' for MySql/MariaDB or '**Postgres**' for PostgreSQL) username, password, database according to your environment.
   1. Security\Salt: Replace \_\_SALT\_\_ with an arbitrary string (will be done automatically, if composer install method is used).
   1. If [admin interface](6-Admin-interface) shall be used later, one can define user name/password of the initial administrator user at the top of `src/Controller/DbController.php`:
```php
...
class DbController extends AppController
{
    const DEFAULT_ADMIN_USER = 'admin';
    const DEFAULT_ADMIN_PW = 'admin';
    ...
```
1. In `config/preferendum_features.php` configure the features as needed.
1. Upload the 'preferendum' directory to your web server (root-directory or somewhere else)
1. Access `<your installation folder>/Db/install` through your browser (e.g. `yourdomain.com/preferendum/Db/install`)
1. Delete `src/Controller/DbController.php` from your server
1. Enjoy!