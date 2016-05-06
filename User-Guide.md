*N.B. For more information about the commands mentioned here, see [the command reference](https://github.com/Arckenver/Nations/wiki/Commands)*

Nations is a pseudo-roleplay protection plugin. It is very similar to ELgarL's [Towny](http://palmergames.com/towny). It's also similar to Factions but in a less pvp way.

### Nations

Here are the different properties that define a nation.

* **Name:** The nation's name that can be changed. It must be alphanumeric. *(default between 1 and 16 characters)*
* **President:** The unique player that owns the nation.
* **Ministers:** Players with the same rights as the president. They only can't add/remove other ministers or change the president.
* **Citizens:** Players that are in the nation. President and ministers are also citizens.
* **Region:** The nation's territory. It is considered as a horizontal surface that is vertically expanded. It means you can't define a region between layer 20 and 130 for example. Region is claimed by selecting area with golden axe and using `/n claim`. Note that you don't have to care about the height of the points you'll select.
* **Money:** The amount of money the nation has.
* **Upkeeep:** The amount of money the nation has to pay each day not to fall in ruins.

Players can use `/n create <name>` to create a new nation. The territory of the newly created nation will be the block on which the player stands. It costs an amount of money specified in config *(default 2500$)*. The player who creates the nation become its president.