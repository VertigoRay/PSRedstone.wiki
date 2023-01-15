# Instantiating *Redstone*

*Redstone* can be instantiated in one of three way:

- Without parameters: `New-Redstone`
- With a parameter: `New-Redstone $fullPathToSettingsJson`; where the parameter can be cast as `[IO.FileInfo]`, so a UNC path will not work.
- With parameters: `New-Redstone $Publisher $Product $Version $Action`; where all of those parameters are `[string]`s.

If *Redstone* is instantiated with no parameters, [a `settings.json`](#the-settings-json-file) must exist.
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
    "Publisher": "Mozilla",
    "Product": "Firefox RR",
    "Version": "1.2.3"
}
```

Assuming your *Redstone Block* was setup the same as our example above, `Publisher` should be accessed via:

- `$redstone.Settings.JSON.Data.Publisher`
- `$settings.Publisher`

> ℹ: If you instantiate with parameters, the `$settings` variable will be empty.

Anything else in the `settings.json` is arbitrary and is purely for use in your scripts.
See the [Quick Start](#quick-start) for an example.