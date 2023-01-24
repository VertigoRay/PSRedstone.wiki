PSRedstone `2023.1.24.631` functions are fully documented in this article.
This article has been made availble for your convenience and for easy searching.
The same information is availble using the [`Get-Help`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help) function in PowerShell.
The sections of this document have been automatically generated with [platyPS](https://github.com/PowerShell/platyPS) and glued together into a single document.
To review documentation for a previous version of *PSRedstone*, [review the history](Functions/_history).

**Table of Contents:**

- [Assert-RedstoneIsElevated](#assert-redstoneiselevated)
- [Assert-RedstoneIsMutexAvailable](#assert-redstoneismutexavailable)
- [Assert-RedstoneIsNonInteractiveShell](#assert-redstoneisnoninteractiveshell)
- [Dismount-RedstoneWim](#dismount-redstonewim)
- [Get-RedstoneExeFileInfo](#get-redstoneexefileinfo)
- [Get-RedstoneInstalledApplication](#get-redstoneinstalledapplication)
- [Get-RedstoneMsiExitCodeMessage](#get-redstonemsiexitcodemessage)
- [Get-RedstoneMsiTableProperty](#get-redstonemsitableproperty)
- [Get-RedstoneRecursiveRegistryKey](#get-redstonerecursiveregistrykey)
- [Get-RedstoneRegistryValueDoNotExpandEnvironmentName](#get-redstoneregistryvaluedonotexpandenvironmentname)
- [Get-RedstoneRegistryValueOrDefault](#get-redstoneregistryvalueordefault)
- [Get-RedstoneTranslatedErrorCode](#get-redstonetranslatederrorcode)
- [Invoke-RedstoneCmd](#invoke-redstonecmd)
- [Invoke-RedstoneDownload](#invoke-redstonedownload)
- [Invoke-RedstoneElevateCurrentProcess](#invoke-redstoneelevatecurrentprocess)
- [Invoke-RedstoneForceEmptyDirectory](#invoke-redstoneforceemptydirectory)
- [Invoke-RedstoneMSI](#invoke-redstonemsi)
- [Invoke-RedstoneObjectMethod](#invoke-redstoneobjectmethod)
- [Invoke-RedstoneRegistryTakeOwnership](#invoke-redstoneregistrytakeownership)
- [Invoke-RedstoneRun](#invoke-redstonerun)
- [Mount-RedstoneWim](#mount-redstonewim)
- [New-Redstone](#new-redstone)
- [New-RedstoneWim](#new-redstonewim)
- [Set-RedstoneRegsitryKeyPermissions](#set-redstoneregsitrykeypermissions)


***

# Assert-RedstoneIsElevated

Is the current process elevated (running as administrator)?

## SYNTAX

```
Assert-RedstoneIsElevated [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Assert-RedstoneIsElevated
```

Returns `$true` if you're  running as an administrator.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [bool]
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#assert-redstoneiselevated](https://github.com/VertigoRay/PSRedstone/wiki/Functions#assert-redstoneiselevated)


***

# Assert-RedstoneIsMutexAvailable

Wait, up to a timeout value, to check if current thread is able to acquire an exclusive lock on a system mutex.

## SYNTAX

```
Assert-RedstoneIsMutexAvailable [-MutexName] <String> [[-MutexWaitTimeInMilliseconds] <Int32>]
 [<CommonParameters>]
```

## DESCRIPTION
A mutex can be used to serialize applications and prevent multiple instances from being opened at the same time.
Wait, up to a timeout (default is 1 millisecond), for the mutex to become available for an exclusive lock.
This is an internal script function and should typically not be called directly.

## EXAMPLES

### EXAMPLE 1
```
Assert-RedstoneIsMutexAvailable -MutexName 'Global\_MSIExecute' -MutexWaitTimeInMilliseconds 500
```

### EXAMPLE 2
```
Assert-RedstoneIsMutexAvailable -MutexName 'Global\_MSIExecute' -MutexWaitTimeInMilliseconds (New-TimeSpan -Minutes 5).TotalMilliseconds
```

### EXAMPLE 3
```
Assert-RedstoneIsMutexAvailable -MutexName 'Global\_MSIExecute' -MutexWaitTimeInMilliseconds (New-TimeSpan -Seconds 60).TotalMilliseconds
```

## PARAMETERS

### -MutexName
The name of the system mutex.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MutexWaitTimeInMilliseconds
The number of milliseconds the current thread should wait to acquire an exclusive lock of a named mutex.
Default is: $Redstone.Settings.'Test-RedstoneIsMutexAvailable'.MutexWaitTimeInMilliseconds
A wait time of -1 milliseconds means to wait indefinitely.
A wait time of zero does not acquire an exclusive lock but instead tests the state of the wait handle and returns immediately.

```yaml
Type: System.Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 300000
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Boolean
## NOTES
Copyright (C) 2015 - PowerShell App Deployment Toolkit Team
Copyright (C) 2023 - Raymond Piller (VertigoRay)

- [_MSIExecute Mutex](https://learn.microsoft.com/en-us/windows/win32/msi/-msiexecute-mutex)

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions/#assert-redstoneismutexavailable](https://github.com/VertigoRay/PSRedstone/wiki/Functions/#assert-redstoneismutexavailable)


***

# Assert-RedstoneIsNonInteractiveShell

Is the current process running in a non-interactive shell?

## SYNTAX

```
Assert-RedstoneIsNonInteractiveShell [<CommonParameters>]
```

## DESCRIPTION
There are two ways to determine if the current process is in a non-interactive shell:

- See if the user environment is makred as interactive.
- See if powershell was launced with the -NonInteractive

## EXAMPLES

### EXAMPLE 1
```
Assert-RedstoneIsNonInteractiveShell
```

If you're typing this into PowerShell, you should see `$false`.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Boolean
## NOTES
- [Powershell test for noninteractive mode](https://stackoverflow.com/a/34098997/615422)
- [Environment.UserInteractive Property](https://learn.microsoft.com/en-us/dotnet/api/system.environment.userinteractive)
- [About PowerShell.exe: NonInteractive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1#-noninteractive)

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#assert-redstoneisnoninteractiveshell](https://github.com/VertigoRay/PSRedstone/wiki/Functions#assert-redstoneisnoninteractiveshell)


***

# Dismount-RedstoneWim

{{ Fill in the Synopsis }}

## SYNTAX

```
Dismount-RedstoneWim [[-MountPath] <DirectoryInfo>] [-LogFileF <FileInfo>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -LogFileF
{{ Fill LogFileF Description }}

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MountPath
Path to one or more locations.

```yaml
Type: System.IO.DirectoryInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.IO.DirectoryInfo

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS

***

# Get-RedstoneExeFileInfo

Attempt to find the EXE in the provided Path.

## SYNTAX

```
Get-RedstoneExeFileInfo [-Path] <String> [<CommonParameters>]
```

## DESCRIPTION
This functions will go through three steps to find the provided EXE:

- Determine if you provided the full path to the EXE or if it's in the current directory.
- Determine if it can be found under any path in $env:PATH.
- Determine if the locations was registered in the registry.

If one of these is true, it'll stop looking and return the `IO.FileInfo` of the EXE.

## EXAMPLES

### EXAMPLE 1
```
Get-RedstoneExeFileInfo 'notepad.exe'
```

### EXAMPLE 2
```
Get-RedstoneExeFileInfo 'chrome.exe'
```

## PARAMETERS

### -Path
Name of the EXE to search for.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [IO.FileInfo]
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneexefileinfo](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneexefileinfo)


***

# Get-RedstoneInstalledApplication

Retrieves information about installed applications.

## SYNTAX

### Like (Default)
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-WildCard] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### Regex
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-RegEx] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### Exact
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-Exact] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### Eq
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### Productcode
```
Get-RedstoneInstalledApplication [-ProductCode <String>] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves information about installed applications by querying the registry.
You can specify an application name, a product code, or both.
Returns information about application publisher, name & version, product code, uninstall string, quiet uninstall string, install source, location, date, and application architecture.

## EXAMPLES

### EXAMPLE 1
```
Get-RedstoneInstalledApplication -Name 'Adobe Flash'
```

### EXAMPLE 2
```
Get-RedstoneInstalledApplication -ProductCode '{1AD147D0-BE0E-3D6C-AC11-64F6DC4163F1}'
```

## PARAMETERS

### -Name
The name of the application to retrieve information for.
Performs a regex match on the application display name by default.

```yaml
Type: System.String[]
Parameter Sets: Like, Regex, Exact, Eq
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: False
Accept wildcard characters: False
```

### -CaseSensitive
{{ Fill CaseSensitive Description }}

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: Like, Regex, Exact, Eq
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Exact
Specifies that the named application must be matched using the exact name.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: Exact
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WildCard
Specifies that the named application must be matched using a wildcard search.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: Like
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RegEx
{{ Fill RegEx Description }}

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: Regex
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProductCode
The product code of the application to retrieve information for.

```yaml
Type: System.String
Parameter Sets: Productcode
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeUpdatesAndHotfixes
Include matches against updates and hotfixes in results.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UninstallRegKeys
Default: `$global:Redstone.Settings.Functions.Get-InstalledApplication.UninstallRegKeys`

Private Parameter; used for debug overrides.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: @(
            'HKLM:SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall',
            'HKLM:SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall'
        )
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [hashtable[]]
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneinstalledapplication](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneinstalledapplication)


***

# Get-RedstoneMsiExitCodeMessage

Get message for MSI error code

## SYNTAX

```
Get-RedstoneMsiExitCodeMessage [-MsiExitCode] <Int32> [[-MsiLog] <String>] [<CommonParameters>]
```

## DESCRIPTION
Get message for MSI error code by reading it from msimsg.dll

## EXAMPLES

### EXAMPLE 1
```
Get-RedstoneMsiExitCodeMessage -MsiExitCode 1618
```

## PARAMETERS

### -MsiExitCode
{{ Fill MsiExitCode Description }}

```yaml
Type: System.Int32
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -MsiLog
MSI Log File.
Parsed if ErrorCode is 1603.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
This is an internal script function and should typically not be called directly.
- https://learn.microsoft.com/en-us/previous-versions//aa368542(v=vs.85)

Copyright (C) 2015 - PowerShell App Deployment Toolkit Team
Copyright (C) 2023 - Raymond Piller (VertigoRay)

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonemsiexitcodemessage](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonemsiexitcodemessage)


***

# Get-RedstoneMsiTableProperty

Get all of the properties from a Windows Installer database table or the Summary Information stream and return as a custom object.

## SYNTAX

### TableInfo (Default)
```
Get-RedstoneMsiTableProperty [-Path] <String> [-TransformPath <String[]>] [-Table <String>]
 [-TablePropertyNameColumnNum <Int32>] [-TablePropertyValueColumnNum <Int32>] [-ContinueOnError <Boolean>]
 [<CommonParameters>]
```

### SummaryInfo
```
Get-RedstoneMsiTableProperty [-Path] <String> [-TransformPath <String[]>] [-GetSummaryInformation]
 [-ContinueOnError <Boolean>] [<CommonParameters>]
```

## DESCRIPTION
Use the Windows Installer object to read all of the properties from a Windows Installer database table or the Summary Information stream.

## EXAMPLES

### EXAMPLE 1
```
# Retrieve all of the properties from the default 'Property' table.
```

Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -TransformPath 'C:\Package\AppDeploy.mst'
Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -TransformPath 'C:\Package\AppDeploy.mst'

### EXAMPLE 2
```
# Retrieve all of the properties from the 'Property' table and then pipe to Select-Object to select the ProductCode property.
```

Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -TransformPath 'C:\Package\AppDeploy.mst' -Table 'Property' | Select-Object -ExpandProperty ProductCode
Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -TransformPath 'C:\Package\AppDeploy.mst' -Table 'Property' | Select-Object -ExpandProperty ProductCode

### EXAMPLE 3
```
# Retrieves the Summary Information for the Windows Installer database.
```

Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -GetSummaryInformation
Get-RedstoneMsiTableProperty -Path 'C:\Package\AppDeploy.msi' -GetSummaryInformation

## PARAMETERS

### -Path
The fully qualified path to an database file.
Supports .msi and .msp files.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TransformPath
The fully qualified path to a list of MST file(s) which should be applied to the MSI file.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Table
The name of the the MSI table from which all of the properties must be retrieved.
Default is: 'Property'.

```yaml
Type: System.String
Parameter Sets: TableInfo
Aliases:

Required: False
Position: Named
Default value: $(If ([IO.Path]::GetExtension($Path) -eq '.msi') { 'Property' } Else { 'MsiPatchMetadata' })
Accept pipeline input: False
Accept wildcard characters: False
```

### -TablePropertyNameColumnNum
Specify the table column number which contains the name of the properties.
Default is: 1 for MSIs and 2 for MSPs.

```yaml
Type: System.Int32
Parameter Sets: TableInfo
Aliases:

Required: False
Position: Named
Default value: $(If ([IO.Path]::GetExtension($Path) -eq '.msi') { 1 } Else { 2 })
Accept pipeline input: False
Accept wildcard characters: False
```

### -TablePropertyValueColumnNum
Specify the table column number which contains the value of the properties.
Default is: 2 for MSIs and 3 for MSPs.

```yaml
Type: System.Int32
Parameter Sets: TableInfo
Aliases:

Required: False
Position: Named
Default value: $(If ([IO.Path]::GetExtension($Path) -eq '.msi') { 2 } Else { 3 })
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetSummaryInformation
Retrieves the Summary Information for the Windows Installer database.
Summary Information property descriptions: https://msdn.microsoft.com/en-us/library/aa372049(v=vs.85).aspx

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: SummaryInfo
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ContinueOnError
Continue if an error is encountered.
Default is: $true.

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: True
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
This is an internal script function and should typically not be called directly.

Copyright (C) 2015 - PowerShell App Deployment Toolkit Team
Copyright (C) 2023 - Raymond Piller (VertigoRay)

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonemsitableproperty](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonemsitableproperty)


***

# Get-RedstoneRecursiveRegistryKey


## SYNTAX

```
Get-RedstoneRecursiveRegistryKey [-RegPath] <String> [<CommonParameters>]
```

## DESCRIPTION
Recursively probe registry key's sub-key's and values and output a sorted array.

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -RegPath
{{ Fill RegPath Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonerecursiveregistrykey](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonerecursiveregistrykey)


***

# Get-RedstoneRegistryValueDoNotExpandEnvironmentName

Get a registry value without expanding environment variables.

## SYNTAX

```
Get-RedstoneRegistryValueDoNotExpandEnvironmentName [[-Key] <String>] [[-Value] <String>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-RedstoneRegistryValueDoNotExpandEnvironmentName HKCU:\Thing Foo
```

True

## PARAMETERS

### -Key
{{ Fill Key Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Value
{{ Fill Value Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [bool]
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneregistryvaluedonotexpandenvironmentname](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneregistryvaluedonotexpandenvironmentname)


***

# Get-RedstoneRegistryValueOrDefault


## SYNTAX

```
Get-RedstoneRegistryValueOrDefault [[-RegistryKey] <String>] [-RegistryValue] <String> [-DefaultData] <Object>
 [-RegistryKeyRoot <String>] [-DoNotExpand] [-OnlyUseDefaultSettings <Boolean>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -RegistryKey
{{ Fill RegistryKey Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RegistryValue
{{ Fill RegistryValue Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DefaultData
{{ Fill DefaultData Description }}

```yaml
Type: System.Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RegistryKeyRoot
{{ Fill RegistryKeyRoot Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DoNotExpand
Do Not Expand Environment Variables.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -OnlyUseDefaultSettings
For development.

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneregistryvalueordefault](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstoneregistryvalueordefault)


***

# Get-RedstoneTranslatedErrorCode


## SYNTAX

```
Get-RedstoneTranslatedErrorCode [-ErrorCode] <Win32Exception> [-MECM] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -ErrorCode
{{ Fill ErrorCode Description }}

```yaml
Type: System.ComponentModel.Win32Exception
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MECM
{{ Fill MECM Description }}

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.win32exception

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonetranslatederrorcode](https://github.com/VertigoRay/PSRedstone/wiki/Functions#get-redstonetranslatederrorcode)


***

# Invoke-RedstoneCmd

Runs the given command in ComSpec (aka: Command Prompt).

## SYNTAX

```
Invoke-RedstoneCmd [-Cmd] <String> [-KeepOpen] [-StringMod] [-Quiet] [-DisableAutoRun] [-ANSI] [-Unicode]
 [<CommonParameters>]
```

## DESCRIPTION
This just runs a command in ComSpec by passing it to `Invoke-RedstoneRun`.

If you don't *need* ComSpec to run the command, it's normally best to just use `Invoke-RedstoneRun`.

## EXAMPLES

### EXAMPLE 1
```
Invoke-RedstoneCmd "MKLINK /D Temp C:\Temp"
```

## PARAMETERS

### -Cmd
Under normal usage, the string passed in here just gets appended to `cmd.exe /c `.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -KeepOpen
Applies /K instead of /C, but *why would you want to do this?*

/C      Carries out the command specified by string and then terminates
/K      Carries out the command specified by string but remains

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -StringMod
Applies /S:  Modifies the treatment of string after /C or /K (run cmd.exe below)

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Quiet
Applies /Q:  Turns echo off

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -DisableAutoRun
Applies /D:  Disable execution of AutoRun commands from registry (see below)

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ANSI
Applies /A:  Causes the output of internal commands to a pipe or file to be ANSI

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Unicode
Applies /U:  Causes the output of internal commands to a pipe or file to be Unicode

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [Hashtable] As returned from `Invoke-RedstoneRun`.
### @{
###     'Process' = $proc; # The result from Start-Process; as returned from `Invoke-RedstoneRun`.
###     'StdOut'  = $stdout;
###     'StdErr'  = $stderr;
### }
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonecmd](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonecmd)


***

# Invoke-RedstoneDownload

Download a file and validate the checksum.

## SYNTAX

### OutFile (Default)
```
Invoke-RedstoneDownload [-Uri] <Uri> -OutFile <FileInfo> [-Checksum <String>] [<CommonParameters>]
```

### OutFolder
```
Invoke-RedstoneDownload [-Uri] <Uri> -OutFolder <DirectoryInfo> [-Checksum <String>] [<CommonParameters>]
```

## DESCRIPTION
Download a file; use a few methods based on performance preference testing:

- `Start-BitsTransfer`
- `Net.WebClient`
- `Invoke-WebRequest`

If the first one fails, the next one will be tried.
Target directory will be automatically created.
A checksum will be validated if it is supplied.

## EXAMPLES

### EXAMPLE 1
```
Invoke-RedstoneDownload 'https://download3.vmware.com/software/CART23FQ4_WIN_2212/VMware-Horizon-Client-2212-8.8.0-21079405.exe' -OutFile (Join-Path $env:Temp 'VMware-Horizon-Client-2212-8.8.0-21079405.exe')
```

### EXAMPLE 2
```
Invoke-RedstoneDownload 'https://download3.vmware.com/software/CART23FQ4_WIN_2212/VMware-Horizon-Client-2212-8.8.0-21079405.exe' -OutFolder $env:Temp
```

### EXAMPLE 3
```
Invoke-RedstoneDownload 'https://download3.vmware.com/software/CART23FQ4_WIN_2212/VMware-Horizon-Client-2212-8.8.0-21079405.exe' -OutFolder $env:Temp -Checksum 'sha256:a0bac35619328f5f9aa56508572f343f7a388286768b31ab95377c37b052e5ac'
```

## PARAMETERS

### -Uri
Uri to the File to be downloaded.

```yaml
Type: System.Uri
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutFile
The full path of the file to be downloaded.

```yaml
Type: System.IO.FileInfo
Parameter Sets: OutFile
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutFolder
Folder where you want the file to go.
If this is specified, the file name is derived from the last segment of the Uri parameter.

```yaml
Type: System.IO.DirectoryInfo
Parameter Sets: OutFolder
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Checksum
A string containing the Algorithm and the Hash separated by a colon.
For example: "SHA256:AA24A85644ECCCAD7098327899A3C827A6BE2AE1474C7958C1500DCD55EE66D8"

The algorithm should be a valid algorithm recognized by `Get-FileHash`.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonedownload](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonedownload)


***

# Invoke-RedstoneElevateCurrentProcess

Get SeTakeOwnership, SeBackup and SeRestore privileges before executes next lines, script needs Admin privilege

## SYNTAX

```
Invoke-RedstoneElevateCurrentProcess [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Ref: https://stackoverflow.com/a/35843420/17552750

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneelevatecurrentprocess](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneelevatecurrentprocess)


***

# Invoke-RedstoneForceEmptyDirectory


## SYNTAX

```
Invoke-RedstoneForceEmptyDirectory [-Path] <DirectoryInfo> [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
$MountPath.FullName | Invoke-RedstoneForceEmptyDirectory
```

## PARAMETERS

### -Path
Path to one or more locations.

```yaml
Type: System.IO.DirectoryInfo
Parameter Sets: (All)
Aliases: PSPath

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneforceemptydirectory](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneforceemptydirectory)


***

# Invoke-RedstoneMSI

Executes msiexec.exe to perform the following actions for MSI & MSP files and MSI product codes: install, uninstall, patch, repair, active setup.

## SYNTAX

```
Invoke-RedstoneMSI [-Action <String>] [-Path] <String> [-Transforms <String[]>] [-Parameters <String[]>]
 [-SecureParameters] [-Patches <String[]>] [-LoggingOptions <String>] [-WorkingDirectory <String>]
 [-SkipMSIAlreadyInstalledCheck] [-MsiDisplay <String>] [-WindowStyle <String>] [-PassThru <Boolean>]
 [-LogFileF <String>] [<CommonParameters>]
```

## DESCRIPTION
Executes msiexec.exe to perform the following actions for MSI & MSP files and MSI product codes: install, uninstall, patch, repair, active setup.
If the -Action parameter is set to "Install" and the MSI is already installed, the function will exit.
Sets default switches to be passed to msiexec based on the preferences in the XML configuration file.
Automatically generates a log file name and creates a verbose log file for all msiexec operations.
Expects the MSI or MSP file to be located in the "Files" sub directory of the App Deploy Toolkit.
Expects transform files to be in the same directory as the MSI file.

## EXAMPLES

### EXAMPLE 1
```
# Installs an MSI
```

Invoke-RedstoneMSI 'Adobe_FlashPlayer_11.2.202.233_x64_EN.msi'

### EXAMPLE 2
```
# Installs an MSI, applying a transform and overriding the default MSI toolkit parameters
```

Invoke-RedstoneMSI -Action 'Install' -Path 'Adobe_FlashPlayer_11.2.202.233_x64_EN.msi' -Transform 'Adobe_FlashPlayer_11.2.202.233_x64_EN_01.mst' -Parameters '/QN'

### EXAMPLE 3
```
# Installs an MSI and stores the result of the execution into a variable by using the -PassThru option
```

[psobject] $ExecuteMSIResult = Invoke-RedstoneMSI -Action 'Install' -Path 'Adobe_FlashPlayer_11.2.202.233_x64_EN.msi' -PassThru

### EXAMPLE 4
```
# Uninstalls an MSI using a product code
```

Invoke-RedstoneMSI -Action 'Uninstall' -Path '{26923b43-4d38-484f-9b9e-de460746276c}'

### EXAMPLE 5
```
# Installs an MSP
```

Invoke-RedstoneMSI -Action 'Patch' -Path 'Adobe_Reader_11.0.3_EN.msp'

### EXAMPLE 6
```
$msi = @{
```

Action = 'Install'
    Parameters = @(
        'USERNAME="{0}"' -f $settings.Installer.UserName
        'COMPANYNAME="{0}"' -f $settings.Installer.CompanyName
        'SERIALNUMBER="{0}"' -f $settings.Installer.SerialNumber
    )
}

if ([Environment]::Is64BitOperatingSystem) {
    Invoke-RedstoneMSI @msi -Path 'Origin2016Sr2Setup32and64Bit.msi'
} else {
    Invoke-RedstoneMSI @msi -Path 'Origin2016Sr2Setup32Bit.msi'
}

## PARAMETERS

### -Action
The action to perform.
Options: Install, Uninstall, Patch, Repair, ActiveSetup.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Install
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
The path to the MSI/MSP file or the product code of the installed MSI.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: FilePath

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Transforms
The name of the transform file(s) to be applied to the MSI.
Relational paths from the working dir, then the MSI are looked for ...
in that order.
Multiple transforms can be specified; separated by a comma.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Parameters
Overrides the default parameters specified in the XML configuration file.
Install default is: "REBOOT=ReallySuppress /QB!".
Uninstall default is: "REBOOT=ReallySuppress /QN".

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases: Arguments

Required: False
Position: Named
Default value: @('REBOOT=ReallySuppress')
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecureParameters
Hides all parameters passed to the MSI or MSP file from the toolkit Log file.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Patches
The name of the patch (msp) file(s) to be applied to the MSI for use with the "Install" action.
The patch file is expected to be in the same directory as the MSI file.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LoggingOptions
Overrides the default logging options specified in the XML configuration file.
Default options are: "/log" (aka: "/L*v")

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: /log
Accept pipeline input: False
Accept wildcard characters: False
```

### -WorkingDirectory
Overrides the working directory.
The working directory is set to the location of the MSI file.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: $PWD.Path
Accept pipeline input: False
Accept wildcard characters: False
```

### -SkipMSIAlreadyInstalledCheck
Skips the check to determine if the MSI is already installed on the system.
Default is: $false.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -MsiDisplay
Overrides the default MSI Display Settings.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: /qn
Accept pipeline input: False
Accept wildcard characters: False
```

### -WindowStyle
{{ Fill WindowStyle Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Hidden
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns ExitCode, StdOut, and StdErr output from the process.

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: True
Accept pipeline input: False
Accept wildcard characters: False
```

### -LogFileF
When using [Redstone], this will be overridden via $PSDefaultParameters.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: "${env:Temp}\Invoke-RedstoneMsi.{1}.{0}.log"
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Copyright (C) 2015 - PowerShell App Deployment Toolkit Team
Copyright (C) 2023 - Raymond Piller (VertigoRay)

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonemsi](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonemsi)


***

# Invoke-RedstoneObjectMethod

Invoke method on any object.

## SYNTAX

### Positional (Default)
```
Invoke-RedstoneObjectMethod [-InputObject] <Object> [-MethodName] <String> [[-ArgumentList] <Object[]>]
 [<CommonParameters>]
```

### Named
```
Invoke-RedstoneObjectMethod [-InputObject] <Object> [-MethodName] <String> [-Parameter] <Hashtable>
 [<CommonParameters>]
```

## DESCRIPTION
Invoke method on any object with or without using named parameters.

## EXAMPLES

### EXAMPLE 1
```
$ShellApp = New-Object -ComObject 'Shell.Application'
```

$null = Invoke-ObjectMethod -InputObject $ShellApp -MethodName 'MinimizeAll'

Minimizes all windows.

### EXAMPLE 2
```
$ShellApp = New-Object -ComObject 'Shell.Application'
```

$null = Invoke-ObjectMethod -InputObject $ShellApp -MethodName 'Explore' -Parameter @{'vDir'='C:\Windows'}

Opens the C:\Windows folder in a Windows Explorer window.

## PARAMETERS

### -InputObject
Specifies an object which has methods that can be invoked.

```yaml
Type: System.Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MethodName
Specifies the name of a method to invoke.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ArgumentList
Argument to pass to the method being executed.
Allows execution of method without specifying named parameters.

```yaml
Type: System.Object[]
Parameter Sets: Positional
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Parameter
Argument to pass to the method being executed.
Allows execution of method by using named parameters.

```yaml
Type: System.Collections.Hashtable
Parameter Sets: Named
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
This is an internal script function and should typically not be called directly.

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneobjectmethod](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneobjectmethod)


***

# Invoke-RedstoneRegistryTakeOwnership


## SYNTAX

```
Invoke-RedstoneRegistryTakeOwnership [[-RootKey] <String>] [-Key] <String> [[-Sid] <SecurityIdentifier>]
 [[-Recurse] <Boolean>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -RootKey
{{ Fill RootKey Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Key
{{ Fill Key Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sid
{{ Fill Sid Description }}

```yaml
Type: System.Security.Principal.SecurityIdentifier
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Recurse
{{ Fill Recurse Description }}

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: True
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Ref: https://stackoverflow.com/a/35843420/17552750

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneregistrytakeownership](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstoneregistrytakeownership)


***

# Invoke-RedstoneRun

Runs the given command.

## SYNTAX

### Cmd
```
Invoke-RedstoneRun [-Cmd] <String> [-CaptureConsoleOut] [-WorkingDirectory <String>] [-PassThru <Boolean>]
 [-Wait <Boolean>] [-WindowStyle <String>] [-LogFile <FileInfo>] [<CommonParameters>]
```

### FilePath
```
Invoke-RedstoneRun -FilePath <String> [-ArgumentList <String[]>] [-CaptureConsoleOut]
 [-WorkingDirectory <String>] [-PassThru <Boolean>] [-Wait <Boolean>] [-WindowStyle <String>]
 [-LogFile <FileInfo>] [<CommonParameters>]
```

## DESCRIPTION
This command sends a single command to `Start-Process` in a way that is standardized.
For convenience, you can use the `Cmd` parameter, passing a single string that contains your executable and parameters; see examples.

The command will return a `[hashtable]` including the Process results, standard output, and standard error:

```
@{
    'Process' = $proc; # The result from Start-Process.
    'StdOut'  = $stdout; # This is an array, as returned from `Get-Content`.
    'StdErr'  = $stderr; # This is an array, as returned from `Get-Content`.
}
```

This function has been vetted for several years, but if you run into issues, try using `Start-Process`.

## EXAMPLES

### EXAMPLE 1
```
$result = Invoke-RedstoneRun """${firefox_setup_exe}"" /INI=""${ini}"""
```

Use `Cmd` parameter

### EXAMPLE 2
```
$result = Invoke-RedstoneRun -FilePath $firefox_setup_exe -ArgumentList @("/INI=""${ini}""")
```

Use `FilePath` and `ArgumentList` parameters

### EXAMPLE 3
```
$result.Process.ExitCode
```

Get the ExitCode

## PARAMETERS

### -Cmd
This is the command you wish to run, including arguments, as a single string.

```yaml
Type: System.String
Parameter Sets: Cmd
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FilePath
Specifies the optional path and file name of the program that runs in the process.
Enter the name of an executable file or of a document, such as a .txt or .doc file, that is associated with a program on the computer.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.String
Parameter Sets: FilePath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ArgumentList
Specifies parameters or parameter values to use when this cmdlet starts the process.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.String[]
Parameter Sets: FilePath
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -CaptureConsoleOut
{{ Fill CaptureConsoleOut Description }}

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WorkingDirectory
Specifies the location of the executable file or document that runs in the process.
The default is the current folder.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns a process object for each process that the cmdlet started.
By default, this cmdlet does generate output.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: True
Accept pipeline input: False
Accept wildcard characters: False
```

### -Wait
Indicates that this cmdlet waits for the specified process to complete before accepting more input.
This parameter suppresses the command prompt or retains the window until the process finishes.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: True
Accept pipeline input: False
Accept wildcard characters: False
```

### -WindowStyle
Specifies the state of the window that is used for the new process.
The acceptable values for this parameter are: Normal, Hidden, Minimized, and Maximized.

Passes Directly to `Start-Process`; see `Get-Help Start-Process`.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Hidden
Accept pipeline input: False
Accept wildcard characters: False
```

### -LogFile
{{ Fill LogFile Description }}

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [hashtable]
## NOTES

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonerun](https://github.com/VertigoRay/PSRedstone/wiki/Functions#invoke-redstonerun)


***

# Mount-RedstoneWim

{{ Fill in the Synopsis }}

## SYNTAX

```
Mount-RedstoneWim [-ImagePath] <FileInfo> [[-MountPath] <DirectoryInfo>] [-ImageIndex <Int32>]
 [-LogFileF <FileInfo>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -ImageIndex
{{ Fill ImageIndex Description }}

```yaml
Type: System.Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ImagePath
Path to one or more locations.

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases: PSPath

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -LogFileF
{{ Fill LogFileF Description }}

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MountPath
Path to one or more locations.

```yaml
Type: System.IO.DirectoryInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.IO.FileInfo

### System.IO.DirectoryInfo

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS

***

# New-Redstone

Create a RedStone Class.

## SYNTAX

### NoParams (Default)
```
New-Redstone [<CommonParameters>]
```

### SettingsJson
```
New-Redstone [-SettingsJson] <FileInfo> [<CommonParameters>]
```

### ManuallyDefined
```
New-Redstone [-Publisher] <String> [-Product] <String> [-Version] <String> [-Action] <String>
 [<CommonParameters>]
```

## DESCRIPTION
Create a Redstone Class with an easy to use function.

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -SettingsJson
Path to the settings.json file.

```yaml
Type: System.IO.FileInfo
Parameter Sets: SettingsJson
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Publisher
Name of the publisher, like "Mozilla".

```yaml
Type: System.String
Parameter Sets: ManuallyDefined
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Product
Name of the product, like "Firefox ESR".

```yaml
Type: System.String
Parameter Sets: ManuallyDefined
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Version
Version of the product, like "108.0.1".
This was deliberatly not cast as a [version] to allow handling of non-semantic versioning.

```yaml
Type: System.String
Parameter Sets: ManuallyDefined
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Action
Action that is being taken.
This is purely cosmetic and directly affects the log name.
For Example:
    - Using the examples from the Publisher, Product, and Version parameters.
    - Set action to 'install'

The log file name will be: Mozilla Firefox ESR 108.0.1 Install.log

If you don't specify an action, the action will be taken from the name of the script your calling this function from.

```yaml
Type: System.String
Parameter Sets: ManuallyDefined
Aliases:

Required: True
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### `System.Array` with two Values:
###     1. Redstone. The Redstone class
###     2. PSObject. The results of parsing the provided settings.json file. Null if parameters supplied.
## NOTES
Allows access to the Redstone class without having to use `Using Module Redstone`.
    - Ref: https://stephanevg.github.io/powershell/class/module/DATA-How-To-Write-powershell-Modules-with-classes/

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#new-redstone](https://github.com/VertigoRay/PSRedstone/wiki/Functions#new-redstone)


***

# New-RedstoneWim

{{ Fill in the Synopsis }}

## SYNTAX

```
New-RedstoneWim [-ImagePath] <FileInfo> [-CapturePath] <DirectoryInfo> [-Name] <String>
 [[-LogFileF] <FileInfo>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -CapturePath
{{ Fill CapturePath Description }}

```yaml
Type: System.IO.DirectoryInfo
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ImagePath
{{ Fill ImagePath Description }}

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LogFileF
{{ Fill LogFileF Description }}

```yaml
Type: System.IO.FileInfo
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
{{ Fill Name Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS

***

# Set-RedstoneRegsitryKeyPermissions


## SYNTAX

```
Set-RedstoneRegsitryKeyPermissions [[-RootKey] <String>] [[-Key] <String>] [[-Sid] <SecurityIdentifier>]
 [[-Recurse] <Boolean>] [[-RecurseLevel] <Int32>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -RootKey
{{ Fill RootKey Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Key
{{ Fill Key Description }}

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sid
{{ Fill Sid Description }}

```yaml
Type: System.Security.Principal.SecurityIdentifier
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Recurse
{{ Fill Recurse Description }}

```yaml
Type: System.Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RecurseLevel
{{ Fill RecurseLevel Description }}

```yaml
Type: System.Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES
Ref: https://stackoverflow.com/a/35843420/17552750

## RELATED LINKS

[https://github.com/VertigoRay/PSRedstone/wiki/Functions#set-redstoneregsitrykeypermissions](https://github.com/VertigoRay/PSRedstone/wiki/Functions#set-redstoneregsitrykeypermissions)

