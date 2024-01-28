## Get the list of players from the logs
```sh
grep "joined the game" server.log | awk '{print $4}' | sort -u
```