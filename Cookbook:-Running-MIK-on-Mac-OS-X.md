MIK runs very well on OS X. The only known issue is that with toolchains that use the Guzzle HTTP client (for example the CONTENTdm and OAI-PMH toolchains), OS X's default PHP doesn't recognize CA bundles when interacting with remote websites that run https. 

```
[SYSTEM]
verify_ca = false
```

[Cookbook table of contents](The-MIK-Cookbook)