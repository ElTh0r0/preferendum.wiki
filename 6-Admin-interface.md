Configuration option [adminInterface](4-configuration#admininterface) must be enabled to access and use the admin interface, which can be reached by URL `yourdomain.com/preferendum/admin`. The admin interface provides a poll administration as well as an user management.

**Default credentials:** admin/admin

If you are enabling this feature, please change the password after the installation!

## Poll administration
Depending on the user role (see [User management](#user-management) below), one can search, view, edit and delete existing polls.

![admin_interface](https://github.com/user-attachments/assets/7d01d873-3fbf-41a1-b1c9-e5e6349f6f3e)

## User management
One can create, edit and delete three types of users:
* **viewer**:
   * Access every poll (incl. collected [user information](4-configuration#opt_collectuserinfo), if enabled), but cannot edit or delete it.
   * Can reset its own password
* **polladmin**:
   * Same as 'viewer' above
   * Access, edit and delete every poll
   * If [restrictPollCreation](4-configuration#restrictPollCreation) is enabled only 'polladmin' (and 'admin') can create polls
   * If [exportCsv](4-configuration#exportCsv) is enabled only 'polladmin' (and 'admin') can export polls
* **admin**:
   * Same as 'polladmin' above
   * Create, edit and delete users

![user_management](https://github.com/user-attachments/assets/6be7faa1-5ab3-46d4-8cac-8c21faadc0dc)