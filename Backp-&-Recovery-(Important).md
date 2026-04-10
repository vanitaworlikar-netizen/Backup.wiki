
****What is the Backup****

Backup is the process of creating a copy of database data and storing it in a secure location, so that it can be restored in case of system failure, data loss, or accidental deletion.

(Eg. Backing up data is like copying your phone data to Google Drive before resetting your device, so that you can restore it later if needed.)

<img width="685" height="338" alt="image" src="https://github.com/user-attachments/assets/e1434099-abe8-46d1-8228-014ab3c330b0" />

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/924bfeeb-fd26-4a38-9abb-f4e7c68d0da4" />

***

**Types of Backup**

There are two types of backups: one is Physical Backup (OS Backup) and the other is Logical Backup (Table Backup)

**1.** **Physical Backup (OS Backup) :** Copies actual database files like data files, control files, and redo logs. Fast recovery but needs more storage.

**At the OS level, a physical backup includes:**

* Oracle Home – database software files
* Data Files – user and system data
* Control Files – database structure info
* Log Files – redo logs for recovery
* Parameter Files – configuration settings

***

**2.** **Logical Backup (Table Backup):** Exports tables, schemas, or databases in a logical format. Slower recovery but allows selective restore.

**Oracle provides different utilities to take logical backups:**

* Export / Import Utility – for exporting and importing tables or schema.
* Data Pump Utility – faster and more advanced export/import tool.

***

**Physical backup has two types: Cold Backup (Offline Backup) and Hot Backup (Online Backup)**

**Cold Database Backup:**

Cold Backup is nothing but taking the backup when the database is shut down.

* Taken when the database is shut down.
* Fully consistent backup – no changes occur during backup.
* Requires downtime – users cannot access the database.
* No need to back up redo logs or archived redo logs.
* Performed using OS-level copy commands.
* Rarely used in real-time production environments.
* Used for cold database recovery when needed.

**Cold Database Recovery:**

* Simulate a failure where all database files are deleted.
* Delete pfile/spfile, control files, and data files.
* Copy the pfile/spfile from the cold backup location → No Mount stage needed.
* Copy the control files from the cold backup location → Mount stage.
* Copy the data files from the cold backup location → Open stage.

***

* **All transactions that happened after the backup was taken will be lost.**


* **The database can be recovered only up to the point of the backup.**


* **This is always a Complete Recovery, because the backup is fully consistent and does not require redo logs.**


***

**Steps for Cold Backup:**

* Shut down the database using SHUTDOWN IMMEDIATE; (shu immediate)
* Exit from SQL*Plus using EXIT;.(!)

<img width="898" height="601" alt="image" src="https://github.com/user-attachments/assets/8ae53a05-5b3e-430b-b0c4-d84dbdec770d" />

<img width="916" height="98" alt="image" src="https://github.com/user-attachments/assets/be0f620d-f3bd-4e33-bcd5-dcc45fdac5b5" />

***

* copy the Files (cp -r /u01/app/oracle/oradata/PROD /home/oracle/my_backups/)
* verify the files (ls -l /home/oracle/my_backups/PROD)

<img width="770" height="304" alt="image" src="https://github.com/user-attachments/assets/daf7a81b-dd5c-464c-ad59-43c77cd2906b" />

***

**If the .dbf (datafiles), .ctl (control files), and .log (redo log files) are present and successfully copied, it indicates that the cold backup has been completed successfully.**

***

**A cold backup cannot be verified using SQL because it is taken while the database is offline. Verification is done either through OS-level file checks or by performing a test restore.**

***

**Performing Cold Backup :**

* Get the location of all the files to be backed up.
* Parameter file Location : $ORACLE_HOME/dbs

<img width="752" height="332" alt="image" src="https://github.com/user-attachments/assets/1e3dc897-aa83-4c25-abb2-8e9cb7101c4d" />
<img width="727" height="159" alt="image" src="https://github.com/user-attachments/assets/05682c4a-0245-4c16-be30-2b208f037114" />
<img width="749" height="347" alt="image" src="https://github.com/user-attachments/assets/683f0e55-cbf8-4f2e-b2b0-387fd7a866e6" />
<img width="746" height="193" alt="image" src="https://github.com/user-attachments/assets/e7009eee-c0de-4526-a158-ea7ae3e53318" />

***
                                                                                                                                                          
**After shutting down the database, the parameter file (PFILE/SPFILE) is copied to the backup directory to ensure complete recovery.**

<img width="758" height="365" alt="image" src="https://github.com/user-attachments/assets/8b14c979-d67d-448f-98b2-de0016a1ee73" />

***

**Copy Control and Data Files to Backup Directory:**

<img width="756" height="372" alt="image" src="https://github.com/user-attachments/assets/c481c870-e3a5-485d-b2f0-dd71af1bb59d" />

<img width="762" height="498" alt="image" src="https://github.com/user-attachments/assets/3031819b-441c-493b-97ef-a08e75fd5f45" />

***

**Since the backup has been successfully completed, we can now start the database.**