When MIK fetches metadata from CONTENTdm, a CSV file, or a remote OAI repository, it caches the metadata locally so that it doesn't need to retrieve it a second time. When MIK needs the metadata later in its execution cycle (for example, to generate a MODS document), it gets the metadata from its cache instead of the original source. Metadata is cached in the `temp_directory` setting in your .ini file.

MIK also uses the cached metadata between runs, which means that if you run MIK the first time, and then change your configuration or a mapping or template file, you may get unpredictable results. During testing, you may want to tell MIK not to reuse the cached metadata. To do that, clear out the cache after MIK runs, so the cache is empty the next time it runs, which will tell the fetcher to refetch the data. To do this, add this line to the `[WRITER]` section of your .ini file:

```
shutdownhooks[] = "php extras/scripts/shutdownhooks/delete_temp_files.php"
```

This script will delete MIK's cached data just before MIK exists, ensuring that the cache is clean the next time MIK runs.