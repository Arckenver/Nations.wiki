### /nation

* **`/n`**
    * **`info [nation]`** - Gives you information about the given nation, or the nation you're in if none specified.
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

### /nationadmin

### /nationworld