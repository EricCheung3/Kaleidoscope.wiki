# XMPP server installation and configuration

## Introduction

Openfire Server: Openfire is a real time collaboration (RTC) server licensed under the Open Source Apache License. It uses the only widely adopted open protocol for instant messaging, XMPP (also called Jabber). Openfire is incredibly easy to setup and administer, but offers rock-solid security and performance.

XMPP:
Download: [http://www.igniterealtime.org/downloads/](http://www.igniterealtime.org/downloads/) according your system, download the openfire server version.

Before Install: make sure your system already have or support: 

	jdk 1.5 or above, 
	Servlet 2.3,
	Oracle or MySQL Database if you want to use external database not the default database with openfire.

## Installation on Ubuntu:

Download the latest openfire Server: [http://www.igniterealtime.org/downloads/index.jsp](http://www.igniterealtime.org/downloads/index.jsp).

Then decompress it: 
```
	$: tar -xzvf openfire_3_10_0.tar.gz
```
move openfire folder to /opt/: 
```
	$: mv /home/Downloads/openfire /opt/openfire
```
set environment variable in /etc/profile: 
```
	$: vi /etc/profile
	$: echo "export OPENFIRE_HOME=/opt/openfire" | sudo tee -a /etc/profile
	$: echo "export PATH=\$PATH:\$OPENFIRE_HOME/bin" | sudo tee -a /etc/profile
	$: source /etc/profile
```
add executable permission to openfire folder
```
	$: chmod +x $OPENFIRE_HOME/bin/openfire
```
copy /opt/openfire/bin/extra/openfired file to /init.d file
```
	$: sudo cp /opt/openfire/bin/extra/openfired /etc/init.d
```
openfired is a bash file, add executable permission to it.
```
	$: cd /etc/init.d
	$: sudo chmod +x openfired
```
open openfired file, and configure it: change line CMD="./openfire.sh $1" to CMD="./openfire $1"
```
	$: sudo vi openfired
	$: sudo sed -i -e 's@CMD="./openfire.sh $1"@CMD="./openfire $1@g' /etc/init.d/openfired
```
link file: 
```
	$: cd /etc/rc3.d
	$: sudo ln -s ../init.d/openfired openfired
```
Now you can use the openfire command to start or stop openfire server:
```
	$: openfire start
	$: openfire stop
	$: openfire restart
```

## Openfire Configuration:

Now you will use web console to configure your openfire server.

1. http://[server_ip]:9090 or http://localhost:9090, the default username and password are admin. When error happens, you can use 
```$: cat /log/error.log``` to check the error.

2. Language Selection

3. Server Settings

4. Database Settings

	Note: build external database, select jdbc drive, and jdbc URL:
```jdbc……://localhost:port/database_name```
5. Profile Settings

6. Admin Account


