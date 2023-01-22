---
external help file: PSRedstone-help.xml
http: //psappdeploytoolkit.com
Module Name: PSRedstone
online version: http://msdn.microsoft.com/en-us/library/aa368542(v=vs.85).aspx
schema: 2.0.0
---

# Get-RedstoneMsiExitCodeMessage

## SYNOPSIS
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

## RELATED LINKS

[http://msdn.microsoft.com/en-us/library/aa368542(v=vs.85).aspx
http://psappdeploytoolkit.com](http://msdn.microsoft.com/en-us/library/aa368542(v=vs.85).aspx
http://psappdeploytoolkit.com)

