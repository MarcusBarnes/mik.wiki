MIK comes with a script (extras/scripts/remove_files.php) that can be run on a directory to delete all files with specific names. You might want to do this because some operating systems create files that may creep into ingest packages during file copy operations or other common tasks. Two examples are '.Thumbs.db' on Windows and '.DS_Store' on OS X.

To remove these two files from a directory containing a batch of Islandora ingest packages, run the remove_files.php script on the directory immediately prior to ingesting the packages:

```
php remove_files.php -d=/target/directory -l=/path/to/log/file
```

The `-l` (for 'log') option is not required; if you don't include it, the script will print a message for each file it deletes or wants to delete but can't due to permissions problems.

[Cookbook table of contents](The-MIK-Cookbook)