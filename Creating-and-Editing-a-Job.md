Our plugin have multiple configurations that you can use, in this page you will be found all the configurations that you can change (free and premium) and what they do.

# Creating a Job
Create a job is very easy you just need to follow the tutorial above.
1. Go to plugin directory/settings/jobs.yml
2. Here is an example of a job
`  # This is a example of a thief job`<br>
  `thief:`<br>
    `# The display name of the job`<br>
    `displayname: "&cThief"`<br>
    `# The tag of the job`<br>
    `tag: "&c[T]"`<br>
    `# The type of the job`<br>
    `type: "kill"`<br>
    `# What is the job that this job needs to kill [ALL = Well... all jobs xD]`<br>
    `kill-job: "police"`<br>
    `# Put here the default kills, (this change depends on the frequency)`<br>
    `kills: 10`<br>
    `# If the player requires a permission to get the job. List of permission nodes in https://github.com/Picono435/PicoJobs/wiki/Permissions`<br>
    `require-permission: false`<br>
    `# The salary of the job (it will be multiplied by the level and frequency)`<br>
    `salary: 100`<br>
    `# Choose Job Menu settings`<br>
    `gui:`<br>
      `# The slot where the item will go`<br>
      `slot: 12`<br>
      `# The item that you want to represent the job`<br>
      `item: "IRON_SWORD"`<br>
      `# The item data LEGACY ONLY`<br>
      `item-data: 0`<br>
      `# If you want to the item be enchanted or not`<br>
      `enchanted: false`<br>
    `# Set the permissions that this job should have ** PREMIUM ONLY **`<br>
    `# REQUIRES VAULT`<br>
    `permissions: `<br>
      `- kit.use.thief`<br>
3. Change with the type of the job that you want and follow the instructions inside the configuration!

# Editing a Job
Editing a job was never more easy! You just need to follow this small tutorial:
1. Go to plugin directory/settings/jobs.yml
2. Follow the comments and change how you want your job
