_As every Minecraft server must have a nicely set up chat, only on the chat will the player find out how the server is set up. Therefore, today I will show you how to set up a perfect chat with the help of ServerControlRealoaded!_

**First, you need to have plugins on the server: Some plugin for permissions, like ([PermissionsEx](https://dev.bukkit.org/projects/permissionsex) , [LuckPerms](https://luckperms.net/), [UltraPermissions](https://www.spigotmc.org/resources/ultra-permissions.42678/), etc..),** 
**[ServerControlReloaded](https://www.spigotmc.org/resources/71147/) and [TheAPI](https://www.spigotmc.org/resources/✅-theapi-✅-1-7-10-latest.72679/).**
## No actual Method to edit ChatFormat
### **This tutorial will be done in the manner of the LuckPerms plugin**

1. You need to create a group in your permissions plugin, ``/lp creategroup <groupname>``, example: ``/lp creategroup owner_``
2. Then in the SCR plugin, you create a chat format ``/chatformat create <groupname>`` , the group you creating in chat format must match the group you created in your permissions plugin
3. As you create a chat format for your group, you can choose what to do next, either NAME or CHAT
4. We‘ll show you how to set up NAME chat format, ``/chatformat set <groupname> name <prefix>`` , for example: ``/chatformat set owner name [Owner] %player%``
5. Then all you have to do is create a chat format on CHAT, you can create it like this: ``/chatformat set <groupname> chat <format>``, for example: ``/chatformat set owner chat %player% >> %message%``
6. Your chat is set up, so you just want to set it up for each group on your server. Good luck!
### All available commands: ``/chatformat``
## Actual Method to edit ChatFormat
1. open config.yml
2. Edit ChatFormat 
```
ChatFormat:
  # Global Chat Format
  global:
    options:
      enabled: true
      json: false
    chat: "&f<%playername%&f&r> %message%"
    name: "%player%"
 user:
  # Per player ChatFormat
  <nickname>:
    options:
      enabled: true
      json: false
    chat: "%playername% &8> &e%message%"
    name: "&cCustom&4Prefix &b%player%"
  group:
    # Per group ChatFormat
    <group>:
      options:
        enabled: true
        json: false
      chat: "%playername% &8> &5%message%"
      name: "&dHelper &9%player%"
 world:
  # Per world chatformat (global)
  <world>:
    options:
      enabled: true
      json: false
    global:
      chat: "%playername% &8> &d%message%"
      name: "&0[&b%world%&0] &3%player%"
    user:
      # Per world --> Per player chat format
      <nickname>:
        options:
          enabled: true
          json: false
        chat: "%playername% &8> &e%message%"
        name: "&cCustom&4Prefix &b%player%" 
    group:
      # Per world --> per group chatformat
      <group>:
        options:
          enabled: true
          json: false
        chat: "%playername% &8> &3%message%"
        name: "&cAdmin &6%player%"
```