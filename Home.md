# Developer Notes

## neo4j Database Authentication Failure

If you have issues connecting to the neo4j container for OVA in your local environment, it may be that the password is not valid. Here is how you reset it.

* Using Docker, open the Docker cli for the neo4j-hv container
* At the shell, run
* `cd /bin && neo4j stop`
* This command should output `neo4j not running`
* Suggest opening a bash shell for the next commands, run
* `bash`
* This should change your prompt to `root@<container_id>/var/lib/neo4j/bin#` <- this is good.
* Now you need to temporarily disable neo4j auth. This is tricky because there are no editors in the container shell. Not to worry, it can be done! First, backup your existing neo4j configuration.
  * Switch to the conf directory by running
  * `cd /var/lib/neo4j/conf`
  * Make a copy by running
  * `cp neo4j.conf neo4j.conf.bak`
  * Run this command to set auth_enabled=false in the config file
  * `sed -i -- 's/#dbms.security.auth_enabled=false/dbms.security.auth_enabled=false/g' neo4j.conf`
  * Switch back to the Docker shell, run
  * `exit`
  * This should change your prompt back to just a pound symbol.
  * Now startup neo4j again by running
  * `cd /bin && neo4j start`
  * This should tell you something about the Active Graph Database and some directories in use. Good!
* Now we need to change the neo4j password. With auth successfully disabled, we can access the neo4j database. To do this, open a browser on your local machine to...
  * `http://localhost:7474`
  * At the top of this browser window is a white input with a $ prompt. This is a neo4j command prompt. Put the following in the input and hit enter.
  * `:SERVER change-password`
  * You should receive a prompt where you can set a new password.
  * Set the new password to...
  * `hellovoter`
  * When complete, you can close the browser.
* Now we need to enable neo4j auth again.
  * Go back to or open Docker cli again for the container.
  * Stop neo4j by running...
  * `cd /bin && neo4j stop`
  * Suggest opening a bash shell for the next commands, run
  * `bash`
  * This should change your prompt to `root@<container_id>/var/lib/neo4j/bin#` <- this is good.
  * Switch to the conf directory by running
  * `cd /var/lib/neo4j/conf`
  * Update the neo4j conf to re-enable authentication by running this command.
  * `sed -i -- 's/dbms.security.auth_enabled=false/#dbms.security.auth_enabled=false/g' neo4j.conf`
  * Switch back to the Docker shell, run
  * `exit`
  * This should change your prompt back to just a pound symbol.
  * Now startup neo4j again by running
  * `cd /bin && neo4j start`
  * This should tell you something about the Active Graph Database and some directories in use. Good!

**Done!** Just be sure the neo4j password in your .env is `hellovoter` and you should be good to go. You can verify this by logging in with this password in your browser at the same URL used previously. http://localhost:7474

