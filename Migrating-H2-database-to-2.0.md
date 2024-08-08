When updating manually the plugin from version 1.0-beta7a to 1.0-pre a H2 database migration might be needed. In order to do so a SQL script will have to be created to work as an intermediate database between updates.<br>
If you have auto-update enabled in the PicoJobs configuration this migration should be made automatically with no need to any adjustment by you.<br>

_If you are willing to reset all the player data from PicoJobs you can just delete the PicoJobs/storage folder and let the plugin create a new one by restarting the server. If go through this root you can skip all the other explanation on how to fix the issue without deleting PicoJobs player data._

A more manual and deeper explanation can be found in the H2 documentation page [Migration to 2.0](https://www.h2database.com/html/migration-to-v2.html).

To create the SQL script you can run one of these batch files in the plugins/PicoJobs directory. ([Windows bat file](https://github.com/Picono435/PicoJobs/blob/development/migrate-h2.bat), [Unix shell file](https://github.com/Picono435/PicoJobs/blob/development/migrate-h2.sh)).

If you are running your server in a host instead of your local computer it might be easier just downloading the PicoJobs folder, moving the downloaded batch file to that folder, running it and re-uploading it to the host.

After running the file inside the plugins/PicoJobs folder you are ready to go! You can now delete the file and update the plugin like normal.
If you already updated the plugin this process should also work in order to fix the database error on server startup.