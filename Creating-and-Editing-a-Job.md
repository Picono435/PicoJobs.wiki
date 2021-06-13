On this page, you will learn how to edit, create and delete jobs!

# Creating a Job
Create a job is very easy you just need to follow the tutorial above.
1. Go to plugin directory/settings/jobs.yml
2. Copy and paste one of the job examples on the default config
3. Change with the type of job you want and follow the instructions below!

# Editing a Job
Editing a job was never easier! You just need to know some stuff that I will explain right in here.

Let's start first we want to go to the main directory of the plugin (plugins/PicoJobs by default) and go to the settings folder. When you get to the settings folder open the jobs.yml file, here we can find the entire configuration of the jobs. Let's see an example of a job in this configuration file.

`hunter:
    displayname: "&eHunter"
    tag: "&e[H]"
    type: "kill_entity"
    method: 10
    require-permission: false
    salary: 1053
    max-salary: 50000
    salary-frequency: 0.3
    method-frequency: 0.4
    economy: VAULT
    use-whitelist: true
    entity-whitelist: ["COW", "PIG", "CHICKEN", "SHEEP"]
    work-message: "kill %a% animals"
    gui:
      slot: 11
      item: "GOLDEN_SWORD"
      item-data: 0
      enchanted: false`