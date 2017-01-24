Using Windows Explorer to look at a directory that contains image files will generate a cache of image thumbnails with the filename .Thumbs.db. Unfortunately, by default Windows considers it a hidden file so you won't be able see it in Windows Explorer. But, it will be visible to MIK or other command-line utilities, which can lead to some unexpected and very unwanted results.

You can run the following Windows PowerShell command to blast all .Thumbs.db files in a directory and all of its recursive child directories:

```
Get-ChildItem -Path . -Include Thumbs.db -Recurse -Name -Force | Remove-Item -Force
```

The period in this command is actually the directory to start at, in this case the current directory. So, in PowerShell, `cd` to the directory and then run the command.

[Cookbook table of contents](The-MIK-Cookbook)