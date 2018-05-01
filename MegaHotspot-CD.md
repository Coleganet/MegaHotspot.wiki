Welcome to the MegaHotspot wiki!
.OverviewMegaHotspot is a hotspot billing system, based on OpenSource Technology.MegaHotspot useLinux as it's operating system, FreeRadius as RADIUS server and PHP MySQL APACHEtrio for LAMP architecture.MegaHotspot providing pre-configured billing system with web based administration thatreadily get action with very minimum effort.2.Hardware RecruitmentsTo build a hotspot system using MegaHotspot, you need :1.PC with minimal spec :
■
Pentium 3 or superior Easy this days
■
256 MB RAM
■
5 GB Free Space HDD
■
2 network interface (LAN CARD)
■
1 Wireless Access Point (you don't need wireless router feature but a Wireless AP)
■
Switch/Hub (optional, only for wired user)
3.Installing MegaHotspot
Installing Megahotspot is easy, just boot up your PC using MegaHotspot CD, and then follow the instructions. Since MegaHotspot using Ubuntu or Debian distro, you can see the installation details Ubuntu Documentation.

4.Configuring MegaHotspot:
1.Editing Company Info Megahotspot Comes with Company Info editable feature. To edit the company info, please edit the /var/www/system/application/config/megahotspot.php . Edit the entries according to your real condition.

2.Setting Language For now megaHotspot only support two language (English and Bahasa), you could add your language by helping us translate it to another language (please send your email to me).edit the /var/www/system/application/config/config.php$config['language'] = "english";3.Setting Homepage By default, MegaHotspot is only accessible from the server itself (localhost), if you want to remote your billing system you could tell EasyHotspot to change the homepage fromlocahost to your accessible IP Address.Edit /var/www/system/application/config/config.php, find $config['base_url'] line. example:$config['base_url'] = "http://192.168.182.1/ ";192.168.182.1 is your EasyHotspot IP address4.Patching (version 0.1 only)Some people noticed that MegaHotspot is not disconnected expired users when they reached their limit (packet/octet based). It's happenned because FreeRadius didn't know what to do if they reached their limit.Actually there is some instructions written in FreeRadius configuration file, but somehow I forgot to enable it. To fix it just enable the instructions and save it. This is how to do it:edit /etc/freeradius/radiusd.conf file and remove 
#
