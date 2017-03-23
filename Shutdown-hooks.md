MIK can run scripts after it has completed processing all packages. These scripts are called "shutdown hooks" and are enabled in the .ini file's `[WRITER]` section like this:

```
[WRITER]
shutdownhooks[] = "/path/to/first/script"
shutdownhooks[] = "/path/to/second/script"
```

These scripts differ from [post-write hooks](https://github.com/MarcusBarnes/mik/wiki/Post-write-hooks), which run after MIK writes the import package for each object, in that they run after all packages have been generated.

Shutdown hook scripts can be written in any language. They are passed the path to the current MIK configuration file, so any configuration option defined in your .ini file is available within a shutdown hook script.

Every script in the `shutdownhooks[]` list is executed as a background process, so in fact they continue to run after MIK has shut down. Some important implications of this include:

* The scripts cannot send any data back to the main MIK script.
* If the scripts write output files or modify files created by other parts of MIK, the location of those files must be determined from data that is passed into the script as arguments or from within the .ini file.
* The shutdown hook scripts are executed in the order in which they are listed.

Unlike post-write hooks scripts, each shutdown hook script must complete running before the next one starts.

## Logging in shutdown hook scripts

MIK doesn't enforce any particular logging pattern or library within post-write-hook scripts. `generate_fits.php` and `validate_mods.php` provide examples of using [Monolog](https://github.com/Seldaek/monolog), and `object_timer.php` illustrates how to log results using PHP's `file_put_contents()`. If you write your own post-write hooks scripts, you are free to log their results in any way you want.