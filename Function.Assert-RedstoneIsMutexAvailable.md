---
external help file: PSRedstone-help.xml
Module Name: PSRedstone
online version: http://msdn.microsoft.com/en-us/library/aa372909(VS.85).asp
schema: 2.0.0
---

# Assert-RedstoneIsMutexAvailable

## SYNOPSIS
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

## RELATED LINKS

[http://msdn.microsoft.com/en-us/library/aa372909(VS.85).asp](http://msdn.microsoft.com/en-us/library/aa372909(VS.85).asp)

[https://psappdeploytoolkit.com](https://psappdeploytoolkit.com)

