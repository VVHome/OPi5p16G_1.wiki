# Server Backup

## 1. Overview
   - Orange pi Server Details:
     - Hosts Minecraft servers and future bot applications.
     - Single server configuration.

## 2. Backup Strategy
   - Frequency: Daily backups at 5:00 using cron.
   - Type: Full backups.
   - Retention: Keep backups for 200 days.

## 3. Backup Tools and Software
   - Backup Tools: gunzip and shell scripts.

## 4. Storage Infrastructure
   - Backup Storage: Hard drive on a different machine.

## 5. Encryption and Security
   - Encryption: No encryption used.
   - Security: Stored on a separate machine.

## 6. Retention Policy
   - Retention Period: 200 days.
   - Different retention periods for different data types: None specified.

## 7. Monitoring and Alerts
   - Monitoring: No active monitoring in place.
   - Alerts: None configured.

## 8. Disaster Recovery
   - Disaster Recovery Plan: Not implemented.
   - Testing: No testing conducted.

## 9. Versioning and Documentation
   - Backup Configurations: Not versioned.
   - Documentation Structure: None.

## 10. Command Examples
   - Backup Script:
     ```sh
     #!/bin/bash

     # Minecraft servers directory
     SERVERS_DIR="/home/servers"

     # Backups directory
     BACKUP_DIR="${SERVERS_DIR}/backups"

     # Execute the start_server.sh script
     LAUNCHER_SCRIPT="${SERVERS_DIR}/start_server.sh"

     # Create the backup directory if it does not exist
     if [ ! -d "$BACKUP_DIR" ]; then
         mkdir -p "$BACKUP_DIR"
     fi

     # Get a list of screen sessions starting with "minecraft"
     MINECRAFT_SCREENS=$(screen -ls | grep -oE '\S+\.(\S+)' | awk -F'.' '{print $2}')
     
     # Loop through all Minecraft screens
     for SCREEN_NAME in $MINECRAFT_SCREENS; do
         # Stop the session with the "stop" command
         screen -S "$SCREEN_NAME" -p 0 -X stuff "stop$(printf \\r)"
     
         while screen -list | grep -q "$SCREEN_NAME"; do
             echo "Waiting for '${SCREEN_NAME}' to close..."
             sleep 1
         done
     
         cd $SERVERS_DIR

         # Archive the server directory
         DATE=$(date '+%Y-%m-%d_%H-%M-%S')
         tar -czvf "${BACKUP_DIR}/${SCREEN_NAME}_${DATE}.tar.gz" "$SCREEN_NAME"
     done

     # Restart the servers
     nohup ./minecraft_startup.sh &
     ```
   - Files transfer command
     ```sh
     scp servers@orangepi.hole:/home/servers/backups/* Z:\Backups
     ```
   - Cron Job:
     ```sh
     0 5 * * * /home/servers/minecraft_backup.sh
     ```
