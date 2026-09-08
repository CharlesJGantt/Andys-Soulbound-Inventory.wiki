# Compatibility and troubleshooting

Targets Bedrock 26.30+, Standard graphics, Vibrant Visuals, single-player, multiplayer, Realms, BDS and all three dimensions. No Beta APIs, experiments, cheats, or other add-ons required. The owner feature smoke test, Achievement Friendly, and Vibrant Visuals checks passed. Multiplayer and BDS remain unverified because the owner cannot test them locally.

The add-on manages the Keep Inventory gamerule internally, then immediately drops slots excluded by each player's policy. Disable it before removal so the prior gamerule is restored. If the original world already had Keep Inventory on, disabling this add-on restores that state. Do not run another inventory-death, XP, grave, or gamerule manager alongside it. Andy's Soulbound Graves requires vanilla player death drops, so its Behavior Pack must not be active with Soulbound Inventory.

Unretained items can burn, despawn, be picked up, or be lost below the dimension floor. Retained original stacks are not reconstructed. Failed drop spawning restores that slot and logs a warning. A failure can retain more than requested. Creative and Spectator players are exempt from scripted loss; Hardcore and immediate respawn require specific playtests.

**Stick does nothing:** check exact spelling/case, selected hotbar slot and both packs. Close screens and use it on a block or sneak for a full second. Release sneak to repeat.

**Admin access denied:** Operator permission is required. Possessing a renamed stick does not grant access.

**Player choices are locked:** check global self-selection and the player's individual lock. Mode bans also override choices and assignments.

**Everything stays on death:** check mode, loaded version, enabled state and other packs. Inspect the Content Log for a transfer error. Confirm the 0.1.2 packs loaded.

**XP drops are missing:** Keep XP may be active. Below-world XP is lost to the void. For unexpected behavior elsewhere, report level, gamerules and Content Log output so the XP helper can be investigated.

**Achievements unavailable:** the packs include addon declarations and passed the owner's Achievement Friendly check; this cannot restore eligibility to a world already disqualified by cheats or experiments. Verify the world itself remains eligible.

For problems, provide Bedrock version, platform, add-on version, settings, death cause, other packs and Content Log. Use the official project page when released or [AndyTheMakerMC.xyz](https://AndyTheMakerMC.xyz).

Andy's Soulbound Graves offers returning to recover equipment. Soulbound Inventory offers configurable retention. They are separate choices for different Survival preferences; choose one Behavior Pack per world.
