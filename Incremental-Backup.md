To avoid to have backup file spread over several date (when new data where detected), we ALWAYS have a folder called 

completeBackup that stores all the file

and the previous day (as many as you want to keep) they will have interally either a simlink to a completeBackup file, or a file (in case we had new data meanwhile)

the last day will always fully symlink completeBackup.

A practical example:

DDay+0 we perform a FULL backup
we create the folder named DDay+0, that internally has symlink to all the file in completeBackup

DDay+1 we perform a progressive backup
what is marked as append only we only do the backup of the new data store in his folder and finish

The other, if we have new data, we COPY the current file in the DDay+0 folder (last backup time), and we produce a new one.
We create the folder named DDay+1, that internally has symlink to all the file in completeBackup.

completeBackup will again contain the up to date file version
DDay+0 will contain the link (in case of now new data), or the snapshot of the day (if present and we have new data)