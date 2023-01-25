![PSRedstone](https://tinyurl.com/2p8xny2m) is a module used to streamline the installation of Windows applications.
It includes a *Redstone* class, which is the core building block for the included functions.
It is designed to be lightweight and easy to deploy.
While I use [MECM for my CM tool](https://learn.microsoft.com/en-us/mem/configmgr/), you should be able to use *PSRedstone* with [whatever tool you choose](https://www.reddit.com/r/sysadmin/comments/2go43q/comment/ckkydh4/).

**Why did I name this module *Redstone*?**
It should go without saying that [I'm a fan](https://namemc.com/profile/VertigoRay) of [Minecraft](https://www.minecraft.net).
The simplicity of the game and how far you can push things into automation, even without any mods, is quite enthralling.
Obviously, mining [redstone](https://minecraft.fandom.com/wiki/Redstone_Ore) is the first step to building more elaborate creations in Minecraft.
I believe that using PSRedstone will be a good first step to building more elaborate, yet simple, deployment packages.

# Install

Install the *PSRedstone* module from the [PowerShell Gallery](https://powershellgallery.com):

```powershell
Install-Module -Name PSRedstone -Scope CurrentUser
```

Of course, that's useful for doing some initial discovery of this tool, but you likely want to quickly move into the deployment of *PSRedstone*.
For assistance deploying, check out the [*Advance Start* article](/Advanced-Start).
