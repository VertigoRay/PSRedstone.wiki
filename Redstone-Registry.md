The *Redstone* Registry is a location in your registry where you can override some settings.
The default registry key root is: `HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone`.
There is one subkey that will populate automatically with information, the [Versions Used](#key--versions-used) key.
Besides that, this is left for you to override the default settings.

You will want to pay special attention to [Publisher](#key--publisher-vars), [Product](#key--versions-used), and [Organizational Vars](#key--versions-used).
Those can be helpful for you to create overrides in your scripts that use PSRedstone.
They have no direct bearing on the way the Redstone Class or any PSRedstone functions execute.

## Keys: Org Vars

Organizational (Org) Vars are referring to your organization.
Use the keys and values here globally across all of your *Redstone* scripts.

Here's an example of defining these, in the default registry key root.

## Key: Product Vars

## Key: Publisher Vars

## Key: Versions Used

The `VersionsUsed` key logs what version of *PSRedstone* was used and when: `HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone\VersionsUsed`.

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone\VersionsUsed]
"2023.1.1.73413"="2023-01-10T00:00:00.0000000"
"2023.1.12.22299"="2023-01-12T00:00:00.0000000"
"2023.1.13.25604"="2023-01-14T13:39:30.7171814-06:00"
```

> ℹ: The times ending in `T00:00:00.0000000` were created by [my PSRedstone installer script](https://github.com/VertigoRay/PSRedstone/blob/master/Tools/Remediation.ps1), discussed in [Advanced Start](Advanced-Start).

## Value: RegistryKeyRoot

The `RegistryKeyRoot` overrides the main for all other keys.
This will not change where `VersionsUsed` logs to.

Here's an example of moving it to a new location:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone]
"RegistryKeyRoot"="HKEY_LOCAL_MACHINE\\SOFTWARE\\MyOrg\\Config"
```
