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

     # Définir le fuseau horaire à utiliser
     export TZ="America/New_York"

     # Dossier des serveurs Minecraft
     SERVERS_DIR="/home/servers/minecraft"

     # Dossier des backups
     BACKUP_DIR="/home/servers/backups"

     # Cree le dissier backup si il n existe pas
     if [ ! -d "$BACKUP_DIR" ]; then
         mkdir -p "$BACKUP_DIR"
     fi

     # Get a list of screen sessions starting with "minecraft"
     MINECRAFT_SCREENS=$(screen -ls | grep -oE '\S+\.(minecraft)(\S+)' | awk -F'.' '{print $2}')

     # Boucle a travers tous les screen Minecraft
     for SCREEN_NAME in $MINECRAFT_SCREENS; do
         # Arrete la session avec la commande "stop"
         screen -S "$SCREEN_NAME" -p 0 -X stuff "stop$(printf \\r)"

         while screen -list | grep -q "$SCREEN_NAME"; do
             echo "En attente de la fermeture de '${SCREEN_NAME}'..."
             sleep 1
         done

         cd $SERVERS_DIR

         # Archiver le dossier du serveur
         DATE=$(date '+%Y-%m-%d_%H-%M-%S')
         tar -czvf "${BACKUP_DIR}/${SCREEN_NAME}_${DATE}.tar.gz" "$SCREEN_NAME"
     done

     # Relancer les serveurs
     nohup ./startup.sh &
     ```

   - Files transfer command

     ```sh
     scp servers@orangepi.hole:backups/* D:\Backups
     ```
   - Cron Job:

     ```sh
     0 5 * * * /home/servers/minecraft_backup.sh
     ```

   - Backup pruning

     ```py
     import os
     import datetime
     import re
   
     def select_backups(directory):
         today = datetime.date.today()
         three_months_ago = today - datetime.timedelta(days=3*30)  # Assuming 30 days per month for simplicity
       
         for filename in os.listdir(directory):
             if filename.endswith('.tar.gz'):
                 # Extract date from filename using regular expression
                 match = re.search(r'\d{4}-\d{2}-\d{2}', filename)
                 if match:
                     backup_date_str = match.group()
                     backup_date = datetime.datetime.strptime(backup_date_str, '%Y-%m-%d').date()
                   
                     if backup_date < three_months_ago:
                         # Keep a backup per week for fun
                         if backup_date.day % 7 == 0:
                             print(f"Kept backup: {filename}")
                             continue  # Skip deletion
                         else:
                             os.remove(os.path.join(directory, filename))
                             print(f"Deleted backup: {filename}")
   
     # Example usage
     backup_directory = "D:\\Backups"
     select_backups(backup_directory)
     ```
