MIK can run scripts after it has completed processing all packages. These scripts are called "shutdown hooks" and are enabled in the .ini file's `[WRITER]` section like this:

```
[WRITER]
shutdownhooks[] = "/path/to/first/script"
shutdownhooks[] = "/path/to/second/script"
```

These scripts differ from [post-write hooks](https://github.com/MarcusBarnes/mik/wiki/Post-write-hooks), which run after MIK writes the import package for each object, in that they run after all packages have been generated.

Shutdown hook scripts can be written in any language. They are passed the path to the current MIK configuration file, so any configuration option defined in your .ini file is available within a shutdown hook script.

Every script registered in the `shutdownhooks[]` list is executed as a background process, in the order it is listed. Unlike post-write hooks scripts, each shutdown hook script must complete running before the next one starts.

Because they run as background processes, they continue to run after MIK has shut down. Some other implications of them running as background processes include:

* The scripts cannot send any data back to the main MIK script.
* If the scripts write output files or modify files created by other parts of MIK, the location of those files must be determined from data that is passed into the script as arguments or from within the .ini file.

## Logging in shutdown hook scripts

MIK doesn't enforce any particular logging pattern or library within shutdown hook scripts. Louisiana State University Library provides an [example shutdown hook script](https://github.com/MarcusBarnes/mik/blob/master/extras/scripts/shutdownhooks/apply_xslt_with_saxon.php) that illustrates how to use [Monolog](https://github.com/Seldaek/monolog) for logging.