---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: http://msdn.microsoft.com/en-us/library/aa372909(VS.85).asp
schema: 2.0.0
---

# Assert-RedstoneIsNonInteractiveShell

## SYNOPSIS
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

True

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [bool]
## NOTES
References:

- \[Powershell test for noninteractive mode\](https://stackoverflow.com/a/34098997/615422)
- \[Environment.UserInteractive Property\](https://learn.microsoft.com/en-us/dotnet/api/system.environment.userinteractive)
- \[about PowerShell.exe: NonInteractive\](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1#-noninteractive)

## RELATED LINKS
