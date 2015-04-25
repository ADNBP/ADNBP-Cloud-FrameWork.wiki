# User roles & Privileges
To know if a user is auth you just have to ask: `if($this->isAuth()) { ... }`. To auth a user you just have to assign any data through `$this->setAuthUserData({property_name},(multu-type){content})`. This content will be accessible using `$this->getAuthUserData({property_name})` function, and `$this->isAuth()` will return **true**.

To unauth a user you just execute: `$this->setAuth(false);`