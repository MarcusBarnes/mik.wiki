If using CSV files as input is inconvenient, you can replace the CSV fetcher in all CSV toolchains with the Excel fetcher. For this to work, your Excel file must be in Excel 2007/2010/2013 format (extension `.xlsx`), and all cells should be formatted as text.

To use this fetcher in the CSV toolchains, configure your .ini file like this:

```
[FETCHER]
class = Excel
```

[Cookbook table of contents](The-MIK-Cookbook)