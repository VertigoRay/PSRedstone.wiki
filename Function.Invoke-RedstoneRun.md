---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneRun
schema: 2.0.0
---

# Invoke-RedstoneRun

## SYNOPSIS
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
This command sends a single command to \`Start-Process\` in a way that is standardized for Winstall.
For convenience, you can use the \`Cmd\` parameter, passing a single string that contains your executable and parameters; see examples.

The command will return a \`\[hashtable\]\` including the Process results, standard output, and standard error.

This function has been vetted for several years, but if you run into issues, try using \`Start-Process\`.

## EXAMPLES

### EXAMPLE 1
```
# Use `Cmd` parameter
```

$result = Invoke-RedstoneRun """${firefox_setup_exe}"" /INI=""${ini}"""

### EXAMPLE 2
```
# Use `FilePath` and `ArgumentList` parameters
```

$result = Invoke-RedstoneRun -FilePath $firefox_setup_exe -ArgumentList @("/INI=""${ini}""")

### EXAMPLE 3
```
# Get the ExitCode
```

$result = Invoke-RedstoneRun """${firefox_setup_exe}"" /INI=""${ini}"""
$result.Process.ExitCode

## PARAMETERS

### -ArgumentList
Specifies parameters or parameter values to use when this cmdlet starts the process.

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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

### -PassThru
Default: $$true

Returns a process object for each process that the cmdlet started.
By default, this cmdlet does generate output.

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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
Default: $true

Indicates that this cmdlet waits for the specified process to complete before accepting more input.
This parameter suppresses the command prompt or retains the window until the process finishes.

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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
Default: Hidden

Specifies the state of the window that is used for the new process.
The acceptable values for this parameter are: Normal, Hidden, Minimized, and Maximized.

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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

### -WorkingDirectory
Specifies the location of the executable file or document that runs in the process.
The default is the current folder.

Passes Directly to \`Start-Process\`; see \`Get-Help Start-Process\`.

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

### [hashtable]
### @{
### 'Process' = $proc; # The result from Start-Process.
### 'StdOut'  = $stdout; # This is an array, as returned from `Get-Content`.
### 'StdErr'  = $stderr; # This is an array, as returned from `Get-Content`.
### }
## NOTES

## RELATED LINKS

[https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneRun](https://git.cas.unt.edu/winstall/winstall/wikis/Invoke-RedstoneRun)

