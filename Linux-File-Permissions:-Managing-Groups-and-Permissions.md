You should describe how to create groups, add group members and adjust the rwx directory and file permission for user, groups and other so that you can use this as a resource when required to do so again.

Steps: //In this example I am adding the group developer and I am assigning a name of Alice
sudo groupadd developer
sudo usermod -a -G developer(group) Alice(name)

Read (r) = 4
Write (w) = 2
Execute (x) = 1

for example, rwxr-xr--:
Owner: read, write, execute (7)
Group: read, execute (5)
Others: read (4)

within bash
chmod 754 filename

chmod +x filename
chmod -w filename
chmod u = rwx, g = rx, o=r filename

chmod 755 directoryname
ls -l filename

***

Created group developers using groupadd developers
Added user alice to the developers group with usermod -aG developers alice
Set file permissions to rwxr-xr-- using chmod 754 filename
Modified directory permissions to rwxr-xr-x with chmod 755 directoryname