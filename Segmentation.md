## WKS01
* New user in Powershell
```shell
$Password = Read-Host -AsSecureString
```

* Type Password
```shell
New-LocalUser "NEW_ACCOUNT_NAME" -Password $Password -FullName "USER_NAME" -Description "DESCRIPTION"
Add-LocalGroupMember -Group "Administrators" -Member "deployer"
```