## Where to install MIK

MIK does not need to be installed on the same server that Islandora is running on. However, it does need to be installed on a desktop, laptop, or server that can access the content that is being prepared for ingestion into Islandora (e.g., master TIFFs for pages of newspapers being loaded into Islandora). Also, since MIK's output is the input to [Islandora Batch](https://github.com/Islandora/islandora_batch), [Islandora Newspaper Batch](https://github.com/discoverygardenr,/islandora_newspaper_batch), and [Islandora Book Batch](https://github.com/Islandora/islandora_book_batch), it is useful to be able to write that output directly to disk space that Islandora can access. If MIK is installed on a computer that cannot write output to disk space that Islandora can access, you will need to copy MIK's output to a location where the Drush commands for the batch ingest modules can access it.

MIK does not require that you use Drush to ingest content into Islandora. However, if you intend to batch ingest content using a zip file, you will need to [zip up MIK's output yourself](https://github.com/MarcusBarnes/mik/wiki/Cookbook:-Importing-your-packages-into-Islandora). MIK doesn't do that for you.

##  Requirements

MIK can be installed on any computer that has the PHP 5.5.0 (or higher) command-line interface (CLI) installed. All other dependencies are installed using Composer, as described below. MIK does *not* require a web server or PHP's web server integration modules to be installed.

## Installation on Linux/OS X

1. Clone this git repo: `git clone https://github.com/MarcusBarnes/mik.git`
  * Alternatively, download one of the [release](https://github.com/MarcusBarnes/mik/releases) .zip/.tar.gz files, and unzip it.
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

## Installation using the ZIP file provided by Github

We recommend that you use git to clone MIK, because getting the newest version only involves running `git pull` within the mik directory. But, if don't want to use git or can't, you can [download the MIK zip file](https://github.com/MarcusBarnes/mik/archive/master.zip) provided by Github. If you do that, you will still need to install and use composer to set up the external libraries that MIK uses.