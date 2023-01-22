---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneCmd
schema: 2.0.0
---

# Invoke-RedstoneCmd

## SYNOPSIS
Runs the given command in ComSpec (aka: Command Prompt).

## SYNTAX

```
Invoke-RedstoneCmd [-Cmd] <String> [-KeepOpen] [-StringMod] [-Quiet] [-DisableAutoRun] [-ANSI] [-Unicode]
 [<CommonParameters>]
```

## DESCRIPTION
This just runs a command in ComSpec by passing it to \`Invoke-RedstoneRun\`.

If you don't *need* ComSpec to run the command, it's normally best to just use \`Invoke-RedstoneRun\`.

## EXAMPLES

### EXAMPLE 1
```
Invoke-RedstoneCmd "MKLINK /D Temp C:\Temp"
```

## PARAMETERS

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

### -Cmd
Under normal usage, the string passed in here just gets appended to \`cmd.exe /c \`.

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
### 'Process' = $proc; # The result from Start-Process; as returned from `Invoke-RedstoneRun`.
### 'StdOut'  = $stdout;
### 'StdErr'  = $stderr;
### }
## NOTES

## RELATED LINKS

[https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneCmd](https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneCmd)

