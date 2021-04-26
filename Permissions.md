# Page under development (~50% completed)
### Permissions for commands are editable in `Commands.yml` file*
#
### Admin commands
| Command | Permission |
| --- | --- |
| Ban             | ``SCR.Command.Ban``         |
| Ban-ip | ``SCR.Command.BanIP`` |
| Tempban| ``SCR.Command.TempBan``
|Tempbanip| ``SCR.Command.TempBanIP``
|Unban| ``SCR.Command.UnBan``
|UnBanIP| ``SCR.Command.UnBanIP``
|Jail| ``SCR.Command.Jail``
|Setjail| ``SCR.Command.SetJail``
|Deljail| ``SCR.Command.DalJail``
|Tempjail| ``SCR.Command.TempJail``
|Unjail| ``SCR.Command.UnJail``
|Mute| ``SCR.Command.Mute``
|Tempmute| ``SCR.Command.TempMute``
|UnMute| ``SCR.Command.UnMute``
|Warn| ``SCR.Command.Warn``
|Kick| ``SCR.Command.Kick``
|Immune| ``SCR.Command.Immune``
|Accounts| ``SCR.Command.Accounts``
|sudo|``SCR.Command.Sudo``
* ### Tp:
| Command | Permission |
| --- | --- |
|tp| ``SCR.Command.Tp`` ``SCR.Command.Tp.Location`` ``SCR.Command.Tp.Other``
|tphere| ``SCR.Command.TpHere``
|tpAll| ``SCR.Command.TpAll``
|tpa| ``SCR.Command.Tpa``
|tpahere| ``SCR.Command.TpaHere``
|tpaAll| ``SCR.Command.TpaAll``
|tpaAccept| ``SCR.Command.TpaAccept``
|tpadeny| ``SCR.Command.TpaDeny``
|tpacancel| ``SCR.Command.TpaCancel``
|tptoggle| ``SCR.Command.TpToggle`` (bypass ``SCR.Command.TpToggle.Bypass``)
* ### Economy:
>  ### Player:
| Command | Permission |
| --- | --- |
|Balance (player)
|Balance| ``SCR.Command.Economy.Balance``
|Balance (player)| ``SCR.Command.Economy.BalanceOther``
|Balancetop| ``SCR.Command.BalanceTop``
|pay| ``SCR.Command.Pay``
>  ### Admin:
| Command | Permission |
| --- | --- |
|Eco (give/take/set/reset)|
|Eco give| ``SCR.Command.Economy.Give``
|Eco take| ``SCR.Command.Economy.Take``
|Eco set| ``SCR.Command.Economy.Set``
|Eco reset| ``SCR.Command.Economy.Reset``
|Multieconomy| ``SCR.Command.MultiEconomy``
* ### Enchantment commands:
| Command | Permission |
| --- | --- |
|Enchant| ``SCR.Command.Enchant``
|EnchantRemove| ``SCR.Command.EnchantRemove``
|EnchantRemoveAll| ``SCR.Command.EnchantRemoveAll``
* ### Inventory:
| Command | Permission |
| --- | --- |
|CloseInventory| ``SCR.Command.CloseInventory`` 
|ClearInventory (undo/confirm/other)| ``SCR.Command.ClearInventory.Inventory`` ``SCR.Command.ClearInventory.Other`` ``SCR.Command.ClearInventory.Undo``  
|invsee| ``SCR.Command.Inventory``
|workbench| ``SCR.Command.Workbench``
|anvil| ``SCR.Command.Anvil``
* ### Gamemode:
| Command | Permission |
| --- | --- |
|tempgamemode| ``SCR.Command.TempGamemode`` ``SCR.Command.TempGamemode.Info``
|gamemode| ``SCR.Command.GameMode`` ``SCR.Command.GameMode.Other``
> ### Shorcuts for /gamemode (0/1/2/3)
| Command | Permission |
| --- | --- |
|gma| ``SCR.Command.GameModeAdventure`` ``SCR.Command.GameModeAdventure.Other``
|gmc| ``SCR.Command.GameModeCreative`` ``SCR.Command.GameModeCreative.Other``
|gms| ``SCR.Command.GameModeSurvival`` ``SCR.Command.GameModeSurvival.Other``
|gmsp| ``SCR.Command.GameModeSpectator`` ``SCR.Command.GameModeSpectator.Other``
* ### Weather:
| Command | Permission |
| --- | --- |
|Rain|``SCR.Command.Rain``
|Sun|``SCR.Command.Sun``
|Thunder|``SCR.Command.Thunder``
|PlayerRain|``SCR.Command.PlayerRain`` ``SCR.Command.PlayerDay.Other``
|PlayerSun|``SCR.Command.PlayerSun`` ``SCR.Command.PlayerDay.Other``
* ### Message:
| Command | Permission |
| --- | --- |
|broadcast|``SCR.Command.Broadcast``
|SocialSpy|``SCR.Command.SocialSpy``
|Mail|``SCR.Command.Mail``
|Ignore|``SCR.Command.Ignore``
|ClearChat|``SCR.Command.ClearChat``
|HelpOp|``SCR.Command.Helpop``
|msg|``SCR.Command.PrivateMessage`` ``SCR.Command.PrivateMessage.Lock``
|reply|``SCR.Command.PrivateMessage``
* ### Kill:
| Command | Permission |
| --- | --- |
|kill|``SCR.Command.Kill``
|KillAll|``SCR.Command.KillAll``
|Suicide|``SCR.Command.Suicide`` ``SCR.Command.Suicide.other``
* ### NickName
| Command | Permission |
| --- | --- |
|nick|``SCR.Command.Nickname``
|nickreset|``SCR.Command.NicknameReset``
* ### Speed:
| Command | Permission |
| --- | --- |
|WalkSpeed|``SCR.Command.WalkSpeed`` ``SCR.Command.WalkSpeed.Other``
|FlySpeed|``SCR.Command.FlySpeed`` ``SCR.Command.FlySpeed.Other``
* ### Time:
| Command | Permission |
| --- | --- |
|Day|``SCR.Command.Day``
|Night|``SCR.Command.Night``
|PlayerDay|``SCR.Command.PlayerDay``
|PlayerNight|``SCR.Command.PlayerNight``
* ### Warps, Homes and Spawn:
| Command | Permission |
| --- | --- |
|Back|``SCR.Command.Back``
|DelHome|``SCR.Command.DelHome``
|DelWarp|``SCR.Command.DelWarp``
|Home|``SCR.Command.Home``
|HomeOther|``SCR.Command.HomeOther``
|Homes|``SCR.Command.Homes`` ``SCR.Command.Homes.Other``
|Sethome|``SCR.Command.SetHome``
|Setspawn|``SCR.Command.SetSpawn``
|Setwarp|``SCR.Command.SetWarp``
|Spawn|``SCR.Command.Spawn``
|Warp|``SCR.Command.Warp`` ``SCR.Command.Warp.WarpNamePutHere``