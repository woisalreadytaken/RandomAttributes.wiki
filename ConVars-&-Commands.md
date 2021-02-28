## Command

- `sm_ra_refresh` - Refreshes the config.

## ConVars

While this works with custom gamemodes, default values (within parentheses) are set with vanilla play in mind.

- `sm_ra_enabled` (1) - Is Random Attributes enabled?
- `sm_ra_amount` (8) - Amount of random attributes to roll per weapon
- `sm_ra_amountupdate` (0) - Should attributes be rerolled the moment sm_ra_amount is changed?
- `sm_ra_rerolldeath` (1) - Should attributes be rerolled when a player dies?
   - 0: No, only roll once per round
   - 1: Yes, excluding suicides
   - 2: Always
- `sm_ra_rerollslot` (0) - Should attributes be rerolled when a weapon in a slot is changed?
   - Optional setting meant for gamemodes that give you weapons mid-round and you don't want players to be stuck with the same attributes
   - Note: if `sm_ra_rerolldeath` is set to 0, this setting will still work if players choose to switch weapons (or are forced to, such as in the Randomizer gamemode)!
- `sm_ra_activeonly` (0) - Forces the 'provide on active' attribute onto weapons, making (or at least trying its best to make) passive effects only work when a weapon with them is active
- `sm_ra_applyonweaponcreation` (0) - Should attributes be applied when a weapon is created?
   - 0: No, only apply when inventory is refreshed. Meant for vanilla gamemodes or custom gamemodes that only give weapons upon spawning/inventory update (such as Randomizer)
   - 1: Yes. This option makes this plugin compatible with custom gamemodes/plugins that can give you custom weapons mid-round (such as Super Zombie Fortress) but has the side effect of applying attributes twice if weapons are given on player spawn