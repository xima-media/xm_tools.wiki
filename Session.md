# Session

The class Session is a simple interface to TYPO3 Extbase fe_user sessions.

## Usage
```php  
// write data into session
Session::set('your-data-key', $data);

// check whether key in session exists
if (true == Session::has('your-data-key')) {
	$data = Session::get('your-data-key');
}

// remove data from session
Session::remove('your-data-key');
```

## Methodes
```php
// Write data into session  
Session::set('your-data-key', $data); 
  
// Read data from session  
Session::get('your-data-key');

// Check is data in session  
Session::has('your-data-key');

// Remove data from session  
Session::remove('your-data-key');

// Store fe_user session data in database  
Session::persist();

// Fetche fe_user session data from database  
Session::fetch();

// Delete fe_user session data from database  
Session::delete();
```
