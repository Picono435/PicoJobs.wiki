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
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the blocks-whitelist will become the blacklist. [default = false, requires = block-whitelist]
* block-whitelist - The blocks that you want to be broken

### fishing
This type is fired when you fish a fish.
Required fields:
* fish - The fish that you want to be needed (it changes with the frequency)

### place
This type is fired when you place a block.
Required fields:
* blocks- The blocks that you want to be needed (it changes with the frequency)
Optional fields:
* use-whitelist - If you want to use the whitelist or not. If you don't want to use the whitelist the blocks-whitelist will become the blacklist. [default = false, requires = block-whitelist]
* block-whitelist - The blocks that you want to be broken