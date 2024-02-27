## Get the list of players from the logs

* Command:

  ```sh
  grep " joined the game" *.log | awk '{print $4}' | sort -u
  ```

* Explanation:

   `grep " joined the game" *.log`: This filters out lines that contain the string " joined the game" from the Minecraft server log files.

   `awk '{print $4}'`: This extracts the player names from the lines. It assumes that the player name is the fourth field in the log entry. If your log format is different, you may need to adjust the field number accordingly.

   `sort -u`: This sorts the extracted player names and removes duplicates (-u stands for unique).

## Manage a Minecraft server

* To start a server: `screen -dmS minecraft- java -Xms512M -Xmx8G -jar server.jar nogui`.

* To detach the "screen" session: Press `Ctrl + A` and then `Ctrl + D`.

* To return to the "screen" session: `screen -r "session_name"`.

* To list sessions: `screen -ls`.
