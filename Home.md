# Welcome to the elephane wiki!

## Prepare raspi env.
update source
`sudo apt-get update`
### tomcat 7
`sudo apt-get install tomcat7 -y`
### mysql
`sudo apt-get install mysql-server -y`
## Optional
### qt5
`sudo apt-get install qt5-default qt5-image-formats-plugins qt5-qmake qt5keychain-dev -y`
`sudo apt-get install qtcreator qtcreator-data qtcreator-dbg qtcreator-doc -y`

## Config tomcat
Stop tomcat with `sudo service tomcat7 stop`, open tomcat7 configure file with `sudo nano /etc/default/tomcat7 `, add `JAVA_HOME=/usr/lib/jvm/jdk-8-oracle-arm32-vfp-hflt` before end of file. Then `ctrl + x` to save file.
Start tomcat `sudo service tomcat7 start`.

That's all and enjoy :+1: 
