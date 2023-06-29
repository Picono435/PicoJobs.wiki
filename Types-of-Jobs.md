
On this page, you will see a full list of types of jobs and what they do. This page will also explain how different whitelist types work and how should they be configured.

# Types Of Jobs

### KILL
This type is fired when you kill a player.<br>
Whitelist Values: jobs

### BREAK
This type is fired when you break a block.<br>
Whitelist Values: blocks

### FISHING
This type is fired when you fish a fish.<br>
Whitelist Values: items

### PLACE
This type is fired when you place a block.<br>
Whitelist Values: blocks

### CRAFT
This type is fired when you craft an item.<br>
Whitelist Values: items

### TAME
This type is fired when you tame an entity.<br>
Whitelist Values: entities

### SHEAR
This type is fired when you shear an entity.<br>
Whitelist Values: dye

### FILL
This type is fired when you fill a bucket.<br>
Whitelist Values: liquids

### SMELT
This type is fired when you smelt an item.<br>
Whitelist Values: items

### EAT
This type is fired when you eat food.<br>
Whitelist Values: items

### ENCHANTING
This type is fired when you enchant an item.<br>
Whitelist Values: items

### REPAIR
This type is fired when you repair an item.<br>
Whitelist Values: items

### FILL_ENTITY
This type is fired when you take milk from a animal.<br>
Whitelist Values: none

### MOVE
This type is fired when you move.<br>
Whitelist Values: blocks

### TRADE
This type is fired when you trade with a villager.<br>
Whitelist Values: items

### KILL_ENTITY
This type is fired when you kill an entity.<br>
Whitelist Values: entities

### STRIP_LOGS
This type is fired when you strip a log or wood.<br>
Whitelist Values: blocks

# Whitelist Types
**ATTENTION:** New releases starting as of 29/06/2023 (version to be decided) require to have any job whitelist formatted in a specific way. Not following the required format will cause errors in your server.

### ITEM
Any minecraft or modded item.<br>
Format: namespace:path _(e.g: minecraft:diamond_sword)_

### BLOCK
Any minecraft or modded block.<br>
Format: namespace:path _(e.g: minecraft:diamond_block)_

### ENTITY
Any minecraft or modded entity type.<br>
Format: namespace:path _(e.g: minecraft:cow)_

### DYE
Any minecraft dye color.<br>
Format: color _(e.g: green)_

### JOB
Any PicoJobs job.<br>
Format: jobid _(e.g: miner)_
