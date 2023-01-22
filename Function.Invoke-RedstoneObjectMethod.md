---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: http://psappdeploytoolkit.com
schema: 2.0.0
---

# Invoke-RedstoneObjectMethod

## SYNOPSIS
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
# Minimizes all windows.
```

$ShellApp = New-Object -ComObject 'Shell.Application'
$null = Invoke-ObjectMethod -InputObject $ShellApp -MethodName 'MinimizeAll'

### EXAMPLE 2
```
# Opens the C:\Windows folder in a Windows Explorer window.
```

$ShellApp = New-Object -ComObject 'Shell.Application'
$null = Invoke-ObjectMethod -InputObject $ShellApp -MethodName 'Explore' -Parameter @{'vDir'='C:\Windows'}

## PARAMETERS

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

[http://psappdeploytoolkit.com](http://psappdeploytoolkit.com)

