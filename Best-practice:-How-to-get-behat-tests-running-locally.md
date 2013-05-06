How to get behat tests running locally

1. Follow these instructions to install Composer PHP package manager:<br>
  https://github.com/composer/composer<br>
  Help for Mac OS X:<br>
  http://stackoverflow.com/questions/14437588/having-trouble-installing-composer

2. Verify Composer works:<br>
   `~$ composer about`
   
2. Go to your behat directory inside the OpenScholar profile:<br>
  `~$ cd docroot/profile/openscholar/behat`
  
3. Install the dependencies:<br>
  `~$ composer install`
  
4. Run the tests:<br>
  `~$ bin/behat`