---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneRun
schema: 2.0.0
---

# New-Redstone

## SYNOPSIS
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

### -Action
Type: \[string\]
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

### -Product
Type: \[string\]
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

### -Publisher
Type: \[string\]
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

### -SettingsJson
Type: \[string\]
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

### -Version
Type: \[string\]
Version of the product, like "108.0.1".
This was deliberatly not cast as a \[version\] to allow handling of non-semantic versioning.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Array with two Values:
### 1. Redstone. The Redstone class
### 2. PSObject. The results of parsing the provided settings.json file. Null if parameters supplied.
## NOTES
- Allows access to the Redstone class without having to use \`Using Module Redstone\`.
    - Ref: https://stephanevg.github.io/powershell/class/module/DATA-How-To-Write-powershell-Modules-with-classes/

## RELATED LINKS
