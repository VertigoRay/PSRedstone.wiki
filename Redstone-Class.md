The *Redstone* class is a helper class that makes some things a little easier in a way that only a class object can do.
None of the functions in *PSRedstone* rely on the class itself.
However, using the class can augment functionality.
You just need to provide a `settings.json` and a *Redstone Block* ( ͡° ͜ʖ ͡°) at the top of your script to use the module:

# Instantiating *Redstone*

*Redstone* can be instantiated in one of three ways:

- Without parameters: `New-Redstone`
- With a parameter: `New-Redstone $fullPathToSettingsJson`; where the parameter can be cast as `[IO.FileInfo]`, so a UNC path will not work.
- With parameters: `New-Redstone $Publisher $Product $Version $Action`; where all of those parameters are `[string]`s.

If *Redstone* is instantiated with no parameters, [a `settings.json`](#the-settings-json-file) must exist.
The parameters and data in the `settings.json` are just used to make some decisions easier.
For example, 

## The Settings JSON File

*Redstone* will look for the case-insensitive JSON file named `settings.json` file in the following order:

1. In the current working directory using [`$PWD`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables#pwd).
1. In the same directory where the executing script is; the [`$PSScriptRoot`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables#psscriptroot) of the file that instantiated *Redstone*.
1. In the parent of the current working directory using [`$PWD`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables#pwd).
1. In the parent of the directory where the executing script is; the [`$PSScriptRoot`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables#psscriptroot) of the file that instantiated *Redstone*.

If a `settings.json` is provided *Redstone* will import the data to `$Redstone.Settings.JSON.Data`.
To make the data more accessible, *Redstone* will output the JSON data as the second item of the returned array.
That's why we suggest setting up the *Redstone Block* the way we have.

### Sample JSON

At a minimum, the following structure is required:

```json
{
    "Publisher": "Acme",
    "Product": "Rocket",
    "Version": "1.2.3"
}
```

Assuming your *Redstone Block* was set up the same as our example above, `Publisher` should be accessed via:

- `$redstone.Settings.JSON.Data.Publisher`
- `$settings.Publisher`

> ℹ: If you instantiate with parameters, the `$settings` variable will be empty.

Anything else in the `settings.json` is arbitrary and is purely for use in your scripts.
See the [Quick Start](#quick-start) for an example.

# Exploring Redstone Class

This exploration assumes that you've [already installed *PSRedstone*](/#install).
For this article, we'll have an installer for *Acme Rocket 1.2.3* that we're working on.
Here's our `settings.json`:

```json
{
    "Publisher": "Acme",
    "Product": "Rocket",
    "Version": "1.2.3",
    "Installer": {
        "UserName": "VertigoRay",
        "CompanyName": "PSRedstone & Co.",
        "SerialNumber": "bfa7409e-485c-45cf-bd42-1652c2c84e17"
    }
}
```

This is the start of our install script, `install.ps1`:

```powershell
#region Redstone Block
#Requires -Modules PSRedstone
$redstone, $settings = New-Redstone
#endregion Redstone Block
```

## Env

Redstone Env contains calculated versions of environment variables.
It gives you what you likely want from the environment variable without worrying if the process you're in is 32 or 64 bit or if the OS is 32 or 64 bit.
Here are values for each situation:

- 64-bit process:
  - `CommonProgramFiles`: `C:\Program Files\Common Files`
  - `CommonProgramFiles(x86)`: `C:\Program Files (x86)\Common Files`
  - `PROCESSOR_ARCHITECTURE`: `AMD64`
  - `ProgramFiles`: `C:\Program Files`
  - `ProgramFiles(x86)`: `C:\Program Files (x86)`
  - `System32`: `C:\WINDOWS\System32`
  - `SysWOW64`: `C:\WINDOWS\SysWOW64`
- 32-bit process on 64-bit OS:
  - `CommonProgramFiles`: `C:\Program Files\Common Files`
  - `CommonProgramFiles(x86)`: `C:\Program Files (x86)\Common Files`
  - `PROCESSOR_ARCHITECTURE`: `AMD64`
  - `ProgramFiles`: `C:\Program Files`
  - `ProgramFiles(x86)`: `C:\Program Files (x86)`
  - `System32`: `C:\WINDOWS\SysNative`
  - `SysWOW64`: `C:\WINDOWS\SysWOW64`
- 32-bit OS:
  - `CommonProgramFiles`: `C:\Program Files\Common Files`
  - `CommonProgramFiles(x86)`: `C:\Program Files\Common Files`
  - `PROCESSOR_ARCHITECTURE`: `x86`
  - `ProgramFiles`: `C:\Program Files`
  - `ProgramFiles(x86)`: `C:\Program Files`
  - `System32`: `C:\WINDOWS\System32`
  - `SysWOW64`: `C:\WINDOWS\System32`

If you want the process/OS dependent values, just use `$env:`.
This saves you from having to do an `if` statement like this:

```powershell
if ([System.Environment]::Is64BitOperatingSystem) {
    # x64 OS
    if ([System.Environment]::Is64BitProcess) {
        # x64 Process
        $arch = $env:PROCESSOR_ARCHITECTURE
    } else {
        # Running as x86 on x64 OS
        $arch = $env:PROCESSOR_ARCHITEW6432
    }
} else {
    # x86 OS
    $arch = $env:PROCESSOR_ARCHITECTURE
}
```
