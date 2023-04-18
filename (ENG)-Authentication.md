Shown commands are related with authentication on server and user configuration.

### /login
**Usage:** `/login [username] <password>`
<br> **Permission:** `NONE`
<br> Login as a moderator.

### /changeauth
**Usage:** `/changeauth`
<br> **Permission:** `SUPER`
<br> Start the process of changing the authentication type.

### /rootpass
**Usage:** `/rootpass <password>`
<br> **Permission:** `SUPER`
<br> Set root password of user and change authentication mode on advanced. It is used if the authentication type change process has already started.

### /adduser
**Usage:** `/adduser <username> <password>`
<br> **Permission:** `MODIFY_USERS`
<br> Add new user with specifiс name and password.

### /removeuser
**Usage:** `/removeuser <username>`
<br> **Permission:** `MODIFY_USERS`
<br> Delete user from server database.

### /listusers
**Usage:** `/listusers`
<br> **Permission:** `MODIFY_USERS`
<br> Get a list about all users from server database.

### /addrole
**Usage:** `/addrole <username> <password>`
<br> **Permission:** `MODIFY_USERS`
<br> Add user role.

### /unmod
**Usage:** `/unmod`
<br> **Permission:** `NONE`
<br> Log out as moderator.

### /changepass
**Usage:** `/changepass [username] <password>`
<br> **Permission:** `NONE`
<br> Changes user password, which uses command. If user has `SUPER` permission he can change password of another user.
