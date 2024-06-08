**ONLY IN DEVELOPMENT BUILDS (STILL IN EXPERIMENTAL)**

On this page, you will be able to learn about what are workzone types and what they are used for.

Workzone Types is an internal feature that helps administrators to make PicoJobs better adapt to their servers. With the workzones features administrators are able to restrict the places where an action gets counted for a work. Workzones can hook into different plugins and mods aswell with some Vanilla features.

# Workzone Types

Our plugin built-in Work Zones:
* BIOME - Only allow work in specific biomes (Minecraft Vanila) | String List - biomes (namespaces)
* WORLD - Only allow work in specific worlds (Minecraft Vanila) | String List - worlds (names)
* WORLDGUARD - Only allow work in specific regions ([WorldGuard Plugin](https://dev.bukkit.org/projects/worldguard)) | String List - regions (names)
* GRIEFPREVENTION - Only allow work in specific claims ([GriefPrevention Plugin](https://www.spigotmc.org/resources/griefprevention.1884/)) | Long List - claims (ids)
* GRIEFDEFENDER - Only allow work in specific claims ([GriefDefender Plugin](https://www.spigotmc.org/resources/1-12-2-1-19-4-griefdefender-claim-plugin-grief-prevention-protection.68900/)) | String List - claims (ids)
* TOWNY - Only allow work in specific towns ([TownyAdvanced Plugin](https://www.spigotmc.org/resources/towny-advanced.72694/)) | String List - towns (names)


**Have a plugin suggestion for us to add here? Send us in our [discord](https://discord.gg/wQj53Hy) or send an issue in the GitHub!**

External plugins Work Zones:
_NONE_

**Want to add your plugin here? Send us in our [discord](https://discord.gg/wQj53Hy) or send an issue in the GitHub!**

If you are a plugin developer you can create your own work zone implementation very easily, check [this](https://github.com/Picono435/PicoJobs/wiki/Using-The-API#adding-your-own-work-zone-implementation) part of the wiki to know how to do it.
