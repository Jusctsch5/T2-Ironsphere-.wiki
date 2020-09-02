The following are commands that can be performed in ironsphere. 
| Command     | Argument      | Description                                                      |
|-------------|---------------|------------------------------------------------------------------|
| #whatis     | [item-name]   | Displays information about a particular item |
| #cast       | [spell-name]  | Attempts to cast the specified spell |
| #sleep      |               | Sleep in an adjacent bed, if able, to restore health and energy. |
| #meditate   |               | Focus your mind to restore health and energy (less effective than sleeping). |
| #wake       |               | Wake up from sleep or meditation.                                |
| #smith      |               | Use an anvil to create or improve weapons or armor |
| #quickbind  | [number 1-0] [#command] | Set a bind to a number to use the specified #command |
| #mount      |               | mount a creature |

The following are skill-focused techniques, which require an amount of skill points to activate
| Command     | Argument      | Skill         |SPReq| Description                                                      |
|-------------|---------------|---------------|-----|--------------------------------------------|
| #say        |               | Speech         | 0   | Speak to all players within an area of your position (RP)|
| #whisper    |               | Speech         | 0   | Speak to all players within an area of your position (smaller than #say, RP)|                                                                  
| #tell       | [player-name]      | Speech         | 0   | Speak directly to another player                                                                 |
| #respond    |               | Speech         | 0   | Respond to a player who has told you something via "#tell"                           |
| #zone       |               | Speech        | 0   | Speak to all players within your zone           |
| #party      |               | Speech        | 0   | Speak to all players in your party                                                                 |
| #shout      |               | Speech        | 3   | Speak to all players within an area of your position (wider than #say)                                            |
| #global     |               | Speech        | 0   | Speak to all members in the server                                                                 |
| #group      |               | Speech        | 6   | Speak to all members of a group                                                                  |
| #guild      |               | Speech        | 10  | Speak to all members within the guild you belong to              |
| #compass    | [town/dungeon]| Sense Heading | 3   |  Used to find the cardinal location of the nearest town or dungeon                                                                 |
| #track      | [player-name] | Sense Heading | 15  | Specifies the location of the provided player                                                                 | 
| #advcompass | [zone]              | Sense Heading | 20  | Find location of specified zone                                                          |
| #trackpack  | [player-name] | Sense Heading | 30  | Specifies the location of the provided player's pack                                                                 |
| #zonelist   |               | Sense Heading | 45  | Lists the zones in ironsphere                                                                 |
| #backstab   |               | Backstabbing  | 15  | Readies a backstab for the next attack, massively increases damage if the back or sides are hit                                                                 |
| #surge      |               | Backstabbing  | 50  | Increase your speed for a duration                                                                 |
| #encumber   |               | Backstabbing  | 150 | Readies an attack that adds additional weight to the target, slowing them                                                                 |
| #shove      |               | Bashing       | 5   | Pushes an enemy away from you                                                               |
| #bash       |               | Bashing       | 15  | Readies a bash for the next attack, dealing more damage and moving enemies                                                                 |
| #distrupt   |               | Bashing       | 50  | Allows the next attack to distrupt any spells being cast by the target                                                                |
| #stun       |               | Bashing       | 170 | Readies an attack that stuns the next target                                                              |
| #cleave     |               | Cleaving      | 15  | Readies an attack that ignores a target's armor                                                                  |
| #beserk     |               | Cleaving      | 50  | Increase your speed for a duration                                                                |
| #targetleg  |               | Cleaving      | 150 | Targets an opponent's leg to reduce their speed for a duration                                                                 |
| #steal      |               | Stealing      | 15  | Attempt to steal from a target                                                                  |
| #pickpocket |               | Stealing      | 50 | Attempt to steal from a target                                                                |
| #mug        |               | Stealing      | 120 | The next attack will attempt to steal from an enemy (better luck from behind)                                                                  |
| #hide       |               | Hiding        | 15  | If successful, turns player invisible for a period                                                                  |
| #focus      |               | Focus         | 15  | Prepares to give the next spell cast an enhanced effect |                                                                 |
| #ignite     |               | Ignite Arrow  | 15  | Ignites the next projectile you fire for additional damage                                                                 |