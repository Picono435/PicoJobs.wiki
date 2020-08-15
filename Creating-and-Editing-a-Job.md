Our plugin have multiple configurations that you can use, in this page you will be found all the configurations that you can change (free and premium) and what they do.

# Creating a Job
Create a job is very easy you just need to follow the tutorial above.
1. Go to plugin directory/settings/jobs.yml
2. Here is an example of a job### 
`  ### This is a example of a thief job`
  `thief:`
    `### The display name of the job`
    `displayname: "&cThief"`
    `### The tag of the job`
    `tag: "&c[T]"`
    `### The type of the job`
    `type: "kill"`
    `### What is the job that this job needs to kill [ALL = Well... all jobs xD]`
    `kill-job: "police"`
    `### Put here the default kills, (this change depends on the frequency)`
    `kills: 10`
    `### If the player requires a permission to get the job. List of permission nodes in https://github.com/Picono435/PicoJobs/wiki/Permissions`
    `require-permission: false`
    `### The salary of the job (it will be multiplied by the level and frequency)`
    `salary: 100`
    `### Choose Job Menu settings`
    `gui:`
      `### The slot where the item will go`
      `slot: 12`
      `### The item that you want to represent the job`
      `item: "IRON_SWORD"`
      `### The item data LEGACY ONLY`
      `item-data: 0`
      `### If you want to the item be enchanted or not`
      `enchanted: false`
    `### Set the permissions that this job should have ** PREMIUM ONLY **`
    `### REQUIRES VAULT`
    `permissions: `
      `- kit.use.thief``
3. Change with the type of the job that you want and follow the instructions inside the configuration!

# Editing a Job
Editing a job was never more easy! You just need to follow this small tutorial:
1. Go to plugin directory/settings/jobs.yml
2. Follow the comments and change how you want your job
