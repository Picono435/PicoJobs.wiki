In this page you will see a full list of types of jobs and what they do.

# Types Of Jobs

### kill
This type is fired when you kill a player.
Required fields:
* kills - The kills that you want to be needed (it changes with the frequency)
Optional fields:
* kill-job - The job that you want that the person kills [default = "all"]

### break
This type is fired when you break a block.
Required fields:
* blocks- The blocks that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the block-whitelist will become the blacklist. [default = false, requires = block-whitelist]
* block-whitelist - The blocks that you want to be broken (it will become blacklist if use-whitelist is setted to false)

### fishing
This type is fired when you fish a fish.
Required fields:
* fish - The fish that you want to be needed (it changes with the frequency)

**1.0-alpha-1 or later ONLY**

### place
This type is fired when you place a block.
Required fields:
* blocks - The blocks that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the block-whitelist will become the blacklist. [default = false, requires = block-whitelist]
* block-whitelist - The blocks that you want to be placed (it will become blacklist if use-whitelist is setted to false)

### craft
This type is fired when you craft a item.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### smelt
This type is fired when you smelt a item.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### eat
This type is fired when you eat a food.
Required fields:
* food - The amount of food that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### brewing
This type is fired when you do a potion.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### enchanting
This type is fired when you enchant a item.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### repair
This type is fired when you repair a item.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)

### milk
This type is fired when you take milk from a cow.
Required fields:
* items - The items that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the item-whitelist will become the blacklist. [default = false, requires = item-whitelist]
* item-whitelist - The items that you want to be crafted (it will become blacklist if use-whitelist is setted to false)