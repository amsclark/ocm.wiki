The following instructions detail the procedure for installing a Pika CMS site on a Linux, Mac OS or Windows server.  It assumes you have a Windows desktop set up with a P: drive that points to the "pika" user account home directory on the Pika server.  These instructions can be repeated if you need to install more than one Pika site on a single server.

=== Installing a Pika Site on a Linux Server ===
# Create a user account named "pika" on the Linux server.
# Set up a P: drive that is mapped to "/home/pika" on the Linux server using WebDrive/SSH, Samba, or similar methods.
#Download the .ZIP file for the most recent release of Pika CMS from [http://www.pikasoftware.com/files/releases/ www.pikasoftware.com] to your desktop PC.
#Unzip the downloaded file. It will unzip to a folder named "pika_cms-NNN" and a folder named "pika_cms-NNN-custom".
#Choose a unique name for this site. Use only lowercase letters, no spaces. For the purposes of this document, the name "sitename" will be used.
#Connect to your Pika network drive. This is assumed to be P:.
#Rename the "pika_cms-NNN" folder that you just unzipped to "sitename".
#Move the "sitename" folder from your desktop PC to P:.
#Rename the "pika_cms-NNN-custom" folder on your desktop PC to "sitename-custom" and then move it to P:.
#Add following line to Apache's httpd.conf configuration file on the server:
<code>Alias /sitename /home/pika/sitename</code>
On Linux, this file is usually at /etc/httpd/conf/httpd.conf.
#Restart Apache on the server with the following command: 
<code>> service httpd restart</code>.
#Create a new MySQL database named sitename from the command line.
<code>> mysqladmin -u root -p create sitename</code>
#Load all SQL files in /home/pika/sitename/app/sql/install into the new database from the command line.  The structure.sql file needs to loaded first otherwise the default-user.sql, default-groups.sql, and reset-counters.sql loads will fail.
<code>> cat /home/pika/sitename/app/sql/install/structure.sql | mysql -u root -p sitename<br>
> cat /home/pika/sitename/app/sql/install/default-user.sql | mysql -u root -p sitename<br>
> cat /home/pika/sitename/app/sql/install/default-groups.sql | mysql -u root -p sitename<br>
> cat /home/pika/sitename/app/sql/install/reset-counters.sql | mysql -u root -p sitename<br>
> cat /home/pika/sitename/app/sql/install/menus.sql | mysql -u root -p sitename
</code>
#Set a new password for the default "pikasupport" account with the following SQL: 
<code>UPDATE users SET password=MD5('newpassword');</code>
#Edit P:\sitename-custom\config\settings.php, add the hostname of the MySQL server, the name of the new database, plus the MySQL username and password Pika should use to access it.
#If you have any customizations, copy the custom files into the P:/sitename-custom/ folder.

=== Installing a Pika Site on a Mac OS Server ===
# Create a user account named "pika" on the Mac OS server.
# Set up a P: drive that is mapped to "/Users/pika" on the Mac OS server using WebDrive/SSH, Samba, or similar methods.
#Download the .ZIP file for the most recent release of Pika CMS from [http://www.pikasoftware.com/files/releases/ www.pikasoftware.com] to the server.
#Unzip the downloaded file. It will unzip to a folder named "pika_cms-NNN" and a folder named "pika_cms-NNN-custom".
#Choose a unique name for this site. Use only lowercase letters, no spaces. For the purposes of this document, the name "sitename" will be used.
#Connect to your Pika network drive. This is assumed to be P:.
#Rename the "pika_cms-NNN" folder that you just unzipped to "sitename".
#Move the "sitename" folder from your desktop PC to P:.
#Rename the "pika_cms-NNN-custom" folder on your desktop PC to "sitename-custom" and then move it to P:.
#Add following line to Apache's httpd.conf configuration file:
<code>Alias /sitename /home/pika/sitename</code>
On Mac OS, this file is at /etc/httpd/httpd.conf.
#Restart Apache; stop and restart Personal Web Sharing from the Sharing system preferences pane.
#Create a new MySQL database named sitename.
#*<code>> mysqladmin -u root -p create sitename</code>
#Load all SQL files in /home/pika/sitename/app/sql/install into the new database from the command line.  The structure.sql file needs to loaded first otherwise the default-user.sql, default-groups.sql, and reset-counters.sql loads will fail.
<code>> cat /Users/pika/sitename/app/sql/install/structure.sql | mysql -u root -p sitename<br>
> cat /Users/pika/sitename/app/sql/install/default-user.sql | mysql -u root -p sitename<br>
> cat /Users/pika/sitename/app/sql/install/default-groups.sql | mysql -u root -p sitename<br>
> cat /Users/pika/sitename/app/sql/install/reset-counters.sql | mysql -u root -p sitename<br>
> cat /Users/pika/sitename/app/sql/install/menus.sql | mysql -u root -p sitename
</code>
#Set a new password for the default "pikasupport" account with the following SQL: 
#*<code>UPDATE users SET password=MD5('newpassword');</code>
#Edit /Users/pika/sitename-custom/config/settings.php, add the hostname of the MySQL server, the name of the new database, plus the MySQL username and password Pika should use to access it.
#If you have any customizations, copy the custom files into the /Users/pika/sitename-custom/ folder, replacing the default files.

=== Installing a Pika Site on a Windows Server ===
# Create a user account named "pika" on the Windows server.
# Set up a P: drive that is mapped to "C:\Users\pika" on the Windows server using Windows Network Shares or similar methods.
#Download the .ZIP file for the most recent release of Pika CMS from [http://www.pikasoftware.com/files/releases/ www.pikasoftware.com] to the server.
#Unzip the downloaded file. It will unzip to a folder named "pika_cms-NNN" and a folder named "pika_cms-NNN-custom".
#Choose a unique name for this site. Use only lowercase letters, no spaces. For the purposes of this document, the name "sitename" will be used.
#Connect to your Pika network drive. This is assumed to be P:.
#Rename the "pika_cms-NNN" folder that you just unzipped to "sitename".
#Move the "sitename" folder from your desktop PC to P:.
#Rename the "pika_cms-NNN-custom" folder on your desktop PC to "sitename-custom" and then move it to P:.
#Add following line to Apache's httpd.conf configuration file:
<code>Alias /sitename "C:\Users\pika\sitename"</code>
On Windows, it is usually at C:\Program Files\Apache Group\Apache2\conf\httpd.conf.
#Restart Apache by restarting the Apache Web Server system service.
#Create a new MySQL database named sitename.
#*<code>> mysqladmin -u root -p create sitename</code>
#Load all SQL files in /home/pika/sitename/app/sql/install into the new database from the command line.  The structure.sql file needs to loaded first otherwise the default-user.sql, default-groups.sql, and reset-counters.sql loads will fail.
<code>> type C:\Users\pika\sitename\app\sql\install\structure.sql | mysql -u root -p sitename<br>
> type C:\Users\pika\sitename\app\sql\install\default-user.sql | mysql -u root -p sitename<br>
> type C:\Users\pika\sitename\app\sql\install\default-groups.sql | mysql -u root -p sitename<br>
> type C:\Users\pika\sitename\app\sql\install\reset-counters.sql | mysql -u root -p sitename<br>
> type C:\Users\pika\sitename\app\sql\install\menus.sql | mysql -u root -p sitename
</code>
#Set a new password for the default "pikasupport" account with the following SQL: 
#*<code>UPDATE users SET password=MD5('newpassword');</code>
#Edit C:\Users\pika\sitename-custom\config\settings.php, add the hostname of the MySQL server, the name of the new database, plus the MySQL username and password Pika should use to access it.
#If you have any customizations, copy the custom files into the C:\Users\pika\sitename-custom\ folder, replacing the default files.

=== Troubleshooting Errors ===
If you see an error that looks like this:
<pre>
Cannot modify header information - headers already sent by (output started at /var/www/sitename-custom/config/settings.php:33)
File: /var/www/sitename/app/lib/pl.php
Line: 157 
</pre>
The problem is that the variable ''base_directory'' in the '''settings.php''' file has an incorrect path.


[[Admin Manual - Preparing Your PC | Preparing Your PC]] | [[Admin Manual - Configuration | Configuration]]

[[ Pika Admin Manual | Table of Contents]]
