---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: http://psappdeploytoolkit.com
schema: 2.0.0
---

# Get-RedstoneInstalledApplication

## SYNOPSIS
Retrieves information about installed applications.

## SYNTAX

### like (Default)
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-WildCard] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### regex
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-RegEx] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### exact
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-Exact] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### eq
```
Get-RedstoneInstalledApplication [[-Name] <String[]>] [-CaseSensitive] [-IncludeUpdatesAndHotfixes]
 [-UninstallRegKeys <String[]>] [<CommonParameters>]
```

### productcode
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
Type: String[]
Parameter Sets: like, regex, exact, eq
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
Type: SwitchParameter
Parameter Sets: like, regex, exact, eq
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
Type: SwitchParameter
Parameter Sets: exact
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
Type: SwitchParameter
Parameter Sets: like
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
Type: SwitchParameter
Parameter Sets: regex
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
Type: String
Parameter Sets: productcode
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
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UninstallRegKeys
Default: \`$global:Redstone.Settings.Functions.Get-InstalledApplication.UninstallRegKeys\`

Private Parameter; used for debug overrides.

```yaml
Type: String[]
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

## NOTES

## RELATED LINKS

[http://psappdeploytoolkit.com](http://psappdeploytoolkit.com)

