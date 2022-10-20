![Flux Viewer Daemon](https://user-images.githubusercontent.com/26805518/196847762-147efb6c-65ef-4351-97c3-016ad84209b0.PNG)

## Common Flux Daemon Errors

***
### `Daemon sync status - Not Synced`

To fix this issue run multitoolbox option 5 or if your daemon has active connections then you can wait to see if it will catch up.

***

### `Flux Daemon is NOT listening`

This means the daemon service is not currently running. This can either be from a corrupted installation during Toolbox option 2 OR the system was shutdown.

To restart the daemon service run this command `./start_daemon_service.sh`

***

### `Flux Daemon is NOT Installed`

This usually means there was an issue during the installation with toolbox option 2 OR you have multiple users on your system and Flux OS and Flux Daemon are split between two users.

To check your user group use this command. `getent group docker` It should only list the user you created during Toolbox option 1 Docker install.

