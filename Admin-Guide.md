### Installation

Grab the [latest release of Nations](https://github.com/Arckenver/Nations/releases) and put the jar file you got in the `mod` folder of your server.

### In-game admin commands

*N.B. below we call "admins" players that should be able to use admin features of Nations plugin, it can also be moderators depending on your server staff hierarchy*

While users should only have access to `/nation` and `/zone` commands, admins should also use `/nationadmin` (or `/na`) and `/nationworld` (or `/nw`) to have access to more advanced commands.

#### /nationadmin

This command enables you to manage nations without being part of its staff. Its different sub-commands make you able to

* Change nation's president
* Change nation's name
* Force player to join/leave nation
* Give, take or set money to/from/of nation bank
* Delete nation

*See the [full list of commands](https://github.com/Arckenver/Nations/wiki/Commands) to have a detailed list of `/na` commands*

With this command you can also create admin nations.

#### admin nations

Admin nations are nations without president, citizens, money, zones, or claimable block limit. They should be created and managed by admins using the `/na` commands. They can be used to protect special areas like your spawn.

#### /nationworld

*See the [full list of commands](https://github.com/Arckenver/Nations/wiki/Commands) to have a detailed list of `/nw` commands*

### Configuration

Here is the default config file for Nations.
```plain
nations {
    flags {
        explosions=false
        fire=false
        mobs=false
        pvp=false
    }
    perms {
        citizen {
            build=false
            interact=true
        }
        outsider {
            build=false
            interact=false
        }
    }
}
others {
    blocksPerCitizen=1000
    blocksPerSpawn=3500
    maxExtra=5000
    maxNationNameLength=13
    minNationDistance=10
    minNationNameLength=3
}
prices {
    blockClaimPrice=0.3
    extraPrice=0.5
    nationCreationPrice=2500
    unclaimRefundPercentage=0
    upkeepPerCitizen=100
}
worlds {
    DIM-1 {
        enabled=true
        flags {
            explosions=true
            fire=true
            mobs=true
            pvp=true
        }
        perms {
            build=true
            interact=true
        }
    }
    DIM1 {
        enabled=true
        flags {
            explosions=true
            fire=true
            mobs=true
            pvp=true
        }
        perms {
            build=true
            interact=true
        }
    }
    world {
        enabled=true
        flags {
            explosions=true
            fire=true
            mobs=true
            pvp=true
        }
        perms {
            build=true
            interact=true
        }
    }
}
zones {
    perms {
        citizen {
            build=false
            interact=true
        }
        coowner {
            build=true
            interact=true
        }
        outsider {
            build=false
            interact=false
        }
    }
}

```