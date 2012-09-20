OpenScholar uses the [Migrate](http://drupal.org/project/migrate) module to import data from a drupal 6 installation to a drupal 7 one.  The standard update.php upgrade path is not supported.  Instead, we create a new d7 installation and copy data from the legacy database.

## Setup

1. Install D7 with the openscholar profile.
2. Edit D7's settings.php.  Provide credentials to access the d6 database.  Mine looks like this:
`$databases = array (
  'default' =>  
  array (
    'default' =>  
    array (
      'database' => 'scholar7',
      'username' => '**************',
      'password' => '*************',
      'host' => 'localhost',
      'port' => '', 
      'driver' => 'mysql',
      'prefix' => '', 
    ),  
  ),  
);

$databases['legacy'] = array(
  'default' => array(
    'database' => 'legacy
    'username' => '**************',
    'password' => '*****************',
    'host' => 'localhost',
    'port' => '', 
    'driver' => 'mysql',
    'prefix' => '', 
  ),  
);`

## Migration