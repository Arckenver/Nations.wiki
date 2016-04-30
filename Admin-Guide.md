*N.B. we call "admins" players that should be able to use admin features of Nations plugin, it can also be moderators depending on how your server staff hierarchy*

### In-game admin commands

While users should only have access to `/nation` and `/zone` commands, admins should also use `/nationadmin` (or `/na`) and `/nationworld` (or `/nw`) to have access to more advanced commands.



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