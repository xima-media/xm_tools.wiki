# Security


## <a name="FeUser">FeUser</a>

The class FeUser is a simple interface to TYPO3 Extbase fe_user (`$GLOBALS['TSFE']->fe_user`).

## Methodes
```php
// Check whether fe_user exists  
FeUser::isFeUser();

// Get the parsed TSconfig for the fe_user  
FeUser::getUserTSConfig();

// Get the fe_user uid  
FeUser::getUid();

// Get fe_user data  
FeUser::getUser();

//   
FeUser::getUser('username');

// Get the whole fe_user group data  
FeUser::getGroupData();

// Check whether fe_user is authenticated  
FeUser::isAuthenticated();

// Check whether fe_user is authenticated and has given role name   
FeUser::hasRole($role);

// Check whether fe_user is authenticated and has given role id  
FeUser::hasRoleId('role-id'');
```
