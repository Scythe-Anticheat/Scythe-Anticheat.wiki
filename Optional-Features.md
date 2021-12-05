# Introduction
Scythe AntiCheat contains a multitude of additional features which can and will improve the security of your realms. We currently have 9 modules which you can enable.

# Anti-GMA, Anti-GMC, and Anti-GMS
These three modules have been combined into one section due to how similar they are related.<br/>
These features are aimed to blocking some gamemodes.<br/>
Anti-GMA - Blocks players from going to Adventure Mode<br/>
Anti-GMC - Blocks players from going to Creative Mode<br/>
Anti-GMS - Blocks players from going to Survival Mode<br/>

# Remove Command Blocks
This module removes all impluse, chain and repeating command blocks. Some CBE methods spawn in a command block which this module aims to remove.<br/>
⚠️ This will remove **ALL** command blocks near players so beware! ⚠️

# Override Command Blocks Enabled
This module can set `/gamerule commandblocksenabled` to enabled or disables. If enabled, this can prevent a malicious user from breaking all command block functions. If disabled, this can patch all CBE minecart methods.

# Anti-NPC
Anti-NPC (Enabled by default) kills all NPCs from the world. Some CBE methods use NPCs instead of command block minecarts as a way to bypass some anticheat systems<br/>
⚠️ This will remove **ALL** NPCs from the world so beware! ⚠️

# Bedrock Validation
Bedrock Validation validates all bedrock placements, It has different methods of validation depending on which dimension you are currently at.<br/>
Overworld - Replaces the bedrock floor with bedrock and removes all bedrock above y=-59<br/>
Nether - Replaces the bedrock floor and roof with bedrock and removes all bedrock outside of those two areas.


# World Border
Like its name, it will implement a world border from players from passing. It can be set from 1k to 100k. This can be important as many chunks will lead to a higher file size which causes a memory leak to occur.

# No Frost Walker
Hacked clients can spawn in items with the frost walker enchantment with high levels. These items can instantly crash a realm.<br/>
⚠️ This will prevent the player from equipping any type of boots! ⚠️
