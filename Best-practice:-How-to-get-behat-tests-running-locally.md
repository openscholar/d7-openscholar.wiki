How to get behat tests running locally

1. Run the default installation script in your repository root.<br/>
   `~$ cd $REPO && bash default.install.sh`

1. Follow these instructions to install Composer PHP package manager:<br>
  https://github.com/composer/composer<br>
  Help for Mac OS X:<br>
  http://stackoverflow.com/questions/14437588/having-trouble-installing-composer

1. Verify Composer works:<br>
   `~$ composer about`
   
1. Go to your behat directory inside the OpenScholar profile:<br>
  `~$ cd docroot/profiles/openscholar/behat`

1. Install the dependencies:<br>
  `~$ composer install`
  
1. Set your Behat local settings:<br/>
   (probably docroot "http://localhost" and drush alias "self")<br>
  `~$ cp behat.local.yml.example behat.local.yml && vim behat.local.yml`

1. Run the tests:<br>
  `~$ bin/behat`