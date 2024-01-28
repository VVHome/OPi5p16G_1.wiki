## Get the list of players from the logs
```sh
grep " joined the game" *.log | awk '{print $4}' | sort -u
```