Player chemical levels are managed by `ChemicalHandler`s.  These are registered in the same way you'd register a Block or Item in code and extend the `ConsumableChemicalHandler` class.

If you would like to create a custom handler from scratch, then directly extend the class above.  You will need to create definitions for:
- `tickPlayer(Player)` - this method should update the amount of the chemical currently in the player, called once per tick.
- `getEffectsForAmount(float, Level)` - returns a collection of `MobEffectInstance`s based on the amount of the chemical specified.

Optional methods to extend:
- `createCustomChemicalCommandExtension()` - Returns a `LiteralArgumentBuilder` that should contain a get and set subcommand so that the player can see how much of the chemical they have.  If this is left unextended or returns null (by default) then the base template will be used for the `/chemical` command
- `saveExtraPlayerData(Player, CompoundTag)` - Stores any extra data needed for calculating player amounts.  This should not be used to store the actual chemical amount as that is done automatically.
- `loadExtraPlayerData(Player, CompoundTag)` - Loads any extra data needed for calculating player amounts.

## Chemical Handler Templates

If you don't want to create a handler from scratch, 3 templates exist.  With each of these you will still have to create a definition for `getEffectsForAmount(float, Level)`

### HalfLifeChemicalHandler

This Chemical Handler exponentially ticks down the amount of chemical in the player.  In the constructor you will need to specify the half life of the chemical in ticks, a.k.a. the amount of ticks required for half of the chemical to be removed from the player.  This one is the most realistic.

### LinearChemicalHandler

This Chemical Handler removes a specific amount of chemical per tick, until the amount reaches zero.  In the constructor you will need to specify the amount of the chemical to remove per tick.

### StaticChemicalHandler

This ChemicalHandler doesn't remove any chemicals per tick, but if the amount in a player reaches the maximum amount then it will be reset to 0.  In the constructor you will need to specify the maximum amount, and you will need to create a definition for `onMaxAmountReached(Player)`, which is called after the chemical is reset.