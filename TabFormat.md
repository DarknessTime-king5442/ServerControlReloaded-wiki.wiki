**First, you need to have plugins on the server: Some plugin for permissions, like ([PermissionsEx](https://dev.bukkit.org/projects/permissionsex) , [LuckPerms](https://luckperms.net/), [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/), etc..),** 
**[ServerControlReloaded](https://www.spigotmc.org/resources/71147/) and [TheAPI](https://www.spigotmc.org/resources/✅-theapi-✅-1-7-10-latest.72679/).**
## Setup via ``Tablist.yml``
```
Groups:
  default: # Group name 
    NameTag:
      Prefix: "&7&lDefault"
      Suffix: ""
    TabList:
      Prefix: "&7&lDefault"
      Suffix: "%afk%"
      Format: "%tab_prefix%%customname%%tab_suffix%"
  vip:
    NameTag:
      Prefix: "&6&lVIP"
      Suffix: ""
    TabList:
      Prefix: "&6&lVIP"
      Suffix: "%afk%"
      Format: "%tab_prefix%%customname%%tab_suffix%"
```