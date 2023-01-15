The *Redstone* Registry is a location in your registry where you can override some settings.
There is one subkey that will populate automatically with information, the [Versions Used](#key-versions-used) key.
Besides that, this is left for you to override the default settings.

You will want to pay special attention to [Publisher](#key-publisher-vars), [Product](#key-versions-used), and [Organizational Vars](#key-orgs-used).
Those can be helpful for you to create overrides in your scripts that use PSRedstone.
They have no direct bearing on the way the Redstone Class or any PSRedstone functions execute.

**The default registry key root (*RegKeyRoot*) is:**
- `HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone`.

> ℹ: This can be overwritten with [RegistryKeyRoot](#registrykeyroot).

# Keys

These keys will define subkeys under the *RegKeyRoot* key.
If you've overwritten your *RegKeyRoot* key, just adjust the root key accordingly.

## Org

Organizational (Org) Vars are referring to your organization.
Use the keys and values here globally across all of your *Redstone* scripts.

Here's an example of defining these, in the default registry key root.

## Product

The `Product` keys are always subkeys of their respective `Publisher`.
As such, there is no direct way to override the default root key of `Product`.
However, overwriting the `Publisher` root key will inherently overwrite this one.

## Publisher

## Versions Used

The `VersionsUsed` key logs what version of *PSRedstone* was used and when: `HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone\VersionsUsed`.

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone\VersionsUsed]
"2023.1.1.73413"="2023-01-10T00:00:00.0000000"
"2023.1.12.22299"="2023-01-12T00:00:00.0000000"
"2023.1.13.25604"="2023-01-14T13:39:30.7171814-06:00"
```

> ℹ: The times ending in `T00:00:00.0000000` were created by [my PSRedstone installer script](https://github.com/VertigoRay/PSRedstone/blob/master/Tools/Remediation.ps1), discussed in [Advanced Start](Advanced-Start).

# Values

## RegistryKeyRoot

This overrides the main for **all other keys**.
However, this *will not change* where `VersionsUsed` logs to.

Here's an example of moving it to a new location:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone]
"RegistryKeyRoot"="HKEY_LOCAL_MACHINE\\SOFTWARE\\MyOrg\\Config"
```

## RegistryKeyRootOrg

This value sets the [registry key](#org) where the [Org Vars]() are pulled from.

Here's an example of moving it to a new location:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone]
"RegistryKeyRootOrg"="HKEY_LOCAL_MACHINE\\SOFTWARE\\MyOrg"
```

## RegistryKeyRootPublisher

This value sets the registry key where the [Publisher Vars](#publisher) are pulled from.
Inherently, this will also affect where the [Product Vars](#product) are pulled from.

Here's an example of moving it to a new location:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\VertigoRay\PSRedstone]
"RegistryKeyRootPublisher"="HKEY_LOCAL_MACHINE\\SOFTWARE\\MyConfig"
```

This means that if your using *PSRedstone* to install Google Chrome, then your keys will be:

- Publisher Key: `HKEY_LOCAL_MACHINE\SOFTWARE\MyConfig\Google`
- Product Key: `HKEY_LOCAL_MACHINE\SOFTWARE\MyConfig\Google\Chrome`