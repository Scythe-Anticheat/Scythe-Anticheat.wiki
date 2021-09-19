To install Scythe AntiCheat, download the Scythe.AntiCheat.mcpack from the release tab. Once you have it installed import it to Minecraft and apply it to your world. No additional command blocks are required.

To Use the anti-gamemode change check, you have to enable certain commands by using:<br />
/function settings/allowGMA<br />
/function settings/allowGMS<br />
/function settings/allowGMC<br />
/function settings/denyGMA<br />
/function settings/denyGMC<br />
/function settings/denyGMS<br />

If your realm uses NPC's, its extremely recommend to comment out the kill @e[type=npc] in the cbe.mcfunction or all your NPC's will get killed.

If you are using Bedrock Dedicated Server its recommend to enable Authoritative Server Input in your server.properties , It will validate all movements and limit most movement hacks.