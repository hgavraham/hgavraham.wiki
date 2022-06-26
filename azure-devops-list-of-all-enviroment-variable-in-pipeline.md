
## windows agent
```yaml
- task: powershell@2
  inputs:
    targetType: 'inline'
    script: 'get-childitem -Path Env:\ | Format-Table #format-list
```
[Source](https://piotr.gg/bez-kategorii/print-all-environment-variables-in-azure-devops-for-windows-agents-with-powershell.html)

## linux agent
```yaml
TDB
```

[Source - TBD]()