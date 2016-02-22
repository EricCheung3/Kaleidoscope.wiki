# LAMP Server installation configuration


## LAMP Server (Linux-Apache-Mysql-PHP) Install:
 
```
sudo apt-get update
sudo apt-get install apache2 #[you can change port 80 to other port]
sudo apt-get install mysql-server mysql-client mysql-core #[config it by yourself]
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-mysql
```

NOTE: don’t forget to install php5-mysql

Config & Connect to your MySQL, and write code in your project:

under /var/www/ folder, create a test.php file and write code:

```
$: cd /var/www/
$: sudo vi test.php
<?php
    echo "Welcome, I am connecting Android to PHP, MySQL";
?>
```
## Test

Then open your browser with link: ```http://localhost/test.php```

## Create Database and Tables

NOTE: openfire has a database, so we use openfire’s database, Named xmpp

touch event: 
```
create table streamingTouch(
	pid bigint primary key auto_increment,
	username varchar(64) not null,
	roomname varchar(64) not null,
	timestamp char(20) not null,
	coordinate varchar(20) not null,
	annotation text
);
```
```
INSERT INTO streamingTouch(username, roomname, timestamp, coordinate, annotation) VALUES ("tiger@myria","room1","2015-07-27 14:53:33","354.75513,155.79984","it\'s me, just for testing...")
```
JSONObject: {"timestamp":"2015-07-27 14:53:33", "coordinate": "354.75513,155.79984", "user":"tiger@myria", "annotation":"hello "}

chat info:
```
create table streamingChat(
	pid bigint primary key auto_increment,
	username varchar(64) not null,
	roomname varchar(64) not null,
	timestamp char(20) not null,
	content text
);
```
```
INSERT INTO streamingChat(username, roomname, timestamp, content ) VALUES ("tiger@myria","room1","2015-07-27 14:53:33","it\'s me, just for testing...")
```

[***] video streaming storage:
	

	Use php to connect to the Database;
	Basic CRUD operations with PHP
	Android Client
	store touch event URL: http://serverIP/db_insertInfo.php  / db_insertTouchInfo.php
	store chatting info URL: http://serverIP/db_insertChatInfo.php



