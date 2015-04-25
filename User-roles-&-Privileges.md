# Auth & NoAuth User.
To know if a user is auth you just have to ask: `if($this->isAuth()) { ... }`. To auth a user you just have to assign any data through `$this->setAuthUserData({property_name},(multu-type){content})`. This content will be accessible using `$this->getAuthUserData({property_name})` function, and `$this->isAuth()` will return **true**.

To unauth a user you just execute: `$this->setAuth(false);`

# Roles & Privileges
A necessary utility is to manage roles & privileges for an user. For that the framework has:
* `$this->resetRoles();`: to reset any time Roles of a user
* `$this->setRole($rolId, $rolName='', $org = '')`: to assign a specific roll [in a specific organization]. If rolName is not passed it will take _$rolId_ value.
* `$this->hasRoleId($rolId, $org = '')`: to as for a specific roll Id [in a specific organization]
* `$this->hasRoleName($roleName, $org = '')`: to as for a specific roll Name [in a specific organization]
* `$this->getRoles()`: Return an array[{org}][{byName,byId}][{value}] loaded
