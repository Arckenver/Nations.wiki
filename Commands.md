### /nation

* **`/n`**
    * **`info [nation]`** - Gives you information about the given nation, or your nation if none specified.
    * **`here`** - Gives you information about the nation you're standing on, if any.
    * **`list`** - Gives you the list of all nations.
    * **`create <name>`** - Create a nation with the given name. Name must be alphanumeric and between 1 and 16 characters (editable in config).
    * **`deposit <amount>`** - Deposit specified amount of money in your nation's bank
    * **`withdraw <amount>`** - Withdraw specified amount of money from your nation's bank
    * **`claim`** - Make your nation claim the area you've selected with a golden axe. Area must be adjacent to your nation.
    * **`claim outpost`** - Make your nation claim the block your standing on as an outpost. You'll be able to claim normally blocks adjacent to that one. Costs more than a normal claim.
    * **`unclaim`** - Make your nation unclaim thearea you've selected with a golden axe. Area must intersect with your nation's region.
    * **`invite <player>`** - Ask player (must be connected) to join nation.
    * **`join <nation>`** - Ask nation's staff (if any connected) to let you in the nation.
    * **`kick <player>`** - Force player to leave the nation.
    * **`leave`** - Leave your nation. If you are president, use `/n resign` first.
    * **`resign <successor>`** - Set given player as the new nation president. 
    * **`spawn <spawn name>`** - Teleport you to the given spawn.
    * **`setspawn <spawn name>`** - Create a new spawn at your location with the given name.
    * **`delspawn <spawn name>`** - Delete given spawn.
    * **`buyextra <amount>`** - Make your nation buy given number of extra blocks. Extra blocks increase your nation's claim limit. Your nation still need to pay for claim fees to claim those extra blocks.
    * **`minister`**
        * **`add <player>`** - Add given player to nation's ministers.
        * **`remove <player>`** - Remove given player from nation's ministers.
    * **`perm`**
        * **`outsider`**
            * **`build <true|false>`** - Allow/Disallow people who are not in your nation to place or break blocks in your nation.
            * **`interact <true|false>`** - Allow/Disallow people who are not in your nation to open chests, switch doors, push buttons etc in your nation.
        * **`citizen`**
            * **`build <true|false>`** - Allow/Disallow regular citizens of your nation to place or break blocks in your nation.
            * **`interact <true|false>`** - Allow/Disallow regular citizens of your nation to open chests, switch doors, push buttons etc in your nation.
    * **`flag`**
        * **`pvp <true|false>`** - Enable/Disable pvp in your nation's region.
        * **`fire <true|false>`** - Enable/Disable fire spreading in your nation's region.
        * **`mobs <true|false>`** - Enable/Disable mob spawning in your nation's region.
        * **`explosions <true|false>`** - Enable/Disable exposions in your nation's region.

### /zone

* **`/z 
    * **`info [zone]`** - Gives you information about the given zone, or the zone you're standing on if none specified.
    * **`list`** - Gives you the list of all zones in your nation.
    * **`create <name>`** - Create a zone in your nation with the given name defined by the area you've selected with golden axe.
    * **`coowner`**
        * **`add <player>`** - 
        * **`remove <player>`** - 
    * **`setowner <player>`** - 
    * **`delowner`** - 
    * **`sell <amount>`** - 
    * **`buy`** - 
    * **`perm`**
        * **`outsider`**
            * **`build <true|false>`** - Allow/Disallow people who are not in your nation to place or break blocks in your zone.
            * **`interact <true|false>`** - Allow/Disallow people who are not in your nation to open chests, switch doors, push buttons etc in your zone.
        * **`citizen`**
            * **`build <true|false>`** - Allow/Disallow regular citizens of the your nation to place or break blocks in your zone.
            * **`interact <true|false>`** - Allow/Disallow regular citizens of the your nation to open chests, switch doors, push buttons etc in your zone.
        * **`coowner`**
            * **`build <true|false>`** - Allow/Disallow your coowners to place or break blocks in your zone.
            * **`interact <true|false>`** - Allow/Disallow your coowners to open chests, switch doors, push buttons etc in your zone.
    * **`flag`**
        * **`pvp <true|false>`** - Enable/Disable pvp in .
        * **`fire <true|false>`** - Enable/Disable fire spreading in .
        * **`mobs <true|false>`** - Enable/Disable mob spawning in .
        * **`explosions <true|false>`** - Enable/Disable exposions in .

### /nationadmin

* **`/na
    * **`create <name>`** - 
    * **`delete <nation>`** - 
    * **`setname <nation> <name>`** - 
    * **`setpres <nation> <player>`** - 
    * **`forcejoin <nation> <player>`** - 
    * **`forceleave <player>`** - 
    * **`eco <give|take|set> <nation> <amount>
        * **`give <nation> <amount>`** - Give to the given nation's bank the given amount of money
        * **`take <nation> <amount>`** - Take from the given nation's bank the given amount of money
        * **`set <nation> <amount>`** - Set the given nation's money to the given amount
    * **`perm <nation>`**
        * **`outsider`**
            * **`build <true|false>`** - Allow/Disallow 
            * **`interact <true|false>`** - Allow/Disallow 
        * **`citizen`**
            * **`build <true|false>`** - Allow/Disallow 
            * **`interact <true|false>`** - Allow/Disallow 
    * **`flag <nation>`**
        * **`pvp <true|false>`** - Enable/Disable pvp in the given nation.
        * **`fire <true|false>`** - Enable/Disable fire spreading in the given nation.
        * **`mobs <true|false>`** - Enable/Disable mob spawning in the given nation.
        * **`explosions <true|false>`** - Enable/Disable exposions in the given nation.

### /nationworld

* **`/nw
    * **`info [world]`** - 
    * **`list`** - 
    * **`enable <world>`** - 
    * **`disable <world>`** - 
    * **`perm`**
        * **`build <true|false>`** - Allow/Disallow players place or break blocks in the wilderness.
        * **`interact <true|false>`** - Allow/Disallow players open chests, switch doors, push buttons etc in the wilderness.
    * **`flag`**
        * **`pvp <true|false>`** - Enable/Disable pvp in the world you're in.
        * **`fire <true|false>`** - Enable/Disable fire spreading in the world you're in.
        * **`mobs <true|false>`** - Enable/Disable mob spawning in the world you're in.
        * **`explosions <true|false>`** - Enable/Disable exposions in the world you're in.