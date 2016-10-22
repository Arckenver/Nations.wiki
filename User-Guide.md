*N.B. For more information about the commands mentioned here, see [the command reference](https://github.com/Arckenver/Nations/wiki/Commands)*

Nations is a pseudo-roleplay protection plugin. It is very similar to ELgarL's [Towny](http://palmergames.com/towny). It's also similar to Factions but in a less pvp way.

### Nations

Players can use `/n create <name>` to create a new nation. The territory of the newly created nation will be the block on which the player stands. It costs an amount of money specified in config *(default 2500$)*. The player who creates the nation become its president.

⚠️ You should instantly put some money into your nation's bank (using `/n deposit <amount>`) so that it isn't removed during the next upkeep collect.

Here are the different properties that define a nation.

* **Name:** The nation's name that can be changed. It must be alphanumeric. *(default between 1 and 16 characters)*
* **President:** The unique player that owns the nation.
* **Ministers:** Players with the same rights as the president. They only can't add/remove other ministers or change the president. We call *nation staff* the president + its ministers.
* **Citizens:** Players that are in the nation. President and ministers are also citizens.
* **Region:** The nation's territory. It is considered as a horizontal surface that is vertically expanded. It means you can't define a region between layer 20 and 130 for example (you don't have to care about the height of the points you'll select).
* **Money:** The amount of money the nation has.
* **Taxes:** The amount of money citizens (except staff members) has to pay to the nation each day. If player can't pay for taxes, he'll be kicked out of the nation automatically.
* **Upkeep:** The amount of money the nation has to pay each day not to fall into ruins.
* **Zones:** The list of all the zones of the nation.

#### Claims and Outposts

Nation staff can claim an area by selecting it with a golden axe and using the `/n claim` command. The selection process is like in WorldEdit : use right/left click to select your first/second point. The selected area must intersect or at least be adjacent to your nation's region.

You can create outposts using the `/n claim outpost` command. You'll claim the block on which you are standing, you'll then be able to claim around that block using golden axe and `/n claim` command. Claiming an outpost is much more costly than a normal claim *(default 1000$)*.

### Zones

Nation staff can create zone inside the nation's region. Select an area with a golden axe and use `/z create <name>`