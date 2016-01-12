##  Requirements

MIK can be installed on any computer that has the PHP 5.5.0 (or higher) command-line interface installed. There are no other software dependencies.

## Installation on Linux/OS X

1. Clone this git repo.
2. Change into the resulting directory and install Composer by running the following command: `curl -sS https://getcomposer.org/installer | php`
3. Run the following command: `php composer.phar install`
4. MIK is now ready to use.

## Installation on Windows

1. Install PHP and ensure that you can run `php -v` from a command prompt (you will need to adjust your PATH so it can find php.exe).
2. Make sure the required extensions are enabled by adding these lines to your php.ini:

  ```
  extension_dir = "ext"
  extension=php_openssl.dll
  extension=php_mbstring.dll
  ```
3. Clone this git repo (or download the zip if you don't have git).
4. Install composer using "Composer-Setup.exe" linked from the [Composer website](https://getcomposer.org/doc/00-intro.md).
5. In the mik directory, run `composer install`
6. MIK is now ready to use.