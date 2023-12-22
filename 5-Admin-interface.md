Configuration option [adminInterface](3-configuration#admininterface) must be enabled to access and use the admin interface, which can be reached by URL `http://yourdomain.org/preferendum/admin`

**Default credentials:** admin/admin

If you are enabling this feature, please change the password after the installation!

## Poll administration
tba

## User management
One can create, edit and delete three types of users:
* viewer:
   * Access every poll (incl. collected [user information](3-configuration#opt_collectuserinfo), if enabled), but cannot edit or delete it.
   * Can reset its own password
* polladmin:
   * Same as 'viewer' above
   * Access, edit and delete every poll
   * If 'restrictPollCreation' is enabled only 'polladmin' (and 'admin') can create polls
   * If 'exportCsv' is enabled only 'polladmin' (and 'admin') can export polls
* admin:
   * Same as 'polladmin' above
   * Create, edit (incl. password reset) and delete users