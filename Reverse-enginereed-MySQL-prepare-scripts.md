This script will prepare your database for LegionPE-Theta-Base library needs. Note that this script isn't original which was used by LegionPE but was made by "Reverse engineering the MySQL structure" method

```sql
CREATE TABLE teams (
	tid INT PRIMARY KEY, 
	name VARCHAR(32), 
	config INT, 
	points INT,
    descr TEXT
	);
CREATE TABLE tjrequests (
	team INT, 
	user INT,
	type TINYINT(1)
);
CREATE TABLE users (
	uid INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	name VARCHAR(16) NOT NULL UNIQUE,
	tid INT, 
	lid INT,
	config INT, 
	teamjoin INT(11),
	teampts INT, 
	teamrank INT, 
	warnpts INT, 
	nicks TEXT,
	hash VARCHAR(128),
	oldhash VARCHAR(128),
	status BOOLEAN NOT NULL DEFAULT FALSE,
	status_ip CHAR(45),
	status_port MEDIUMINT,
	lastip VARCHAR(45),
	lastses INT(11),
	authuuid VARCHAR(36),
	coins INT,
	pwprefix TEXT,
	pwlen INT,
	registration INT(11),
	laston INT(11),
	ontime INT(11),
	lastgrind INT(11),
	lastwarn INT,
	skin1 BINARY(128) NULL DEFAULT NULL,
	skin2 BINARY(128) NULL DEFAULT NULL,
	rank INT(11),
	email VARCHAR(256),
	emailkey TEXT,
	emailauth INT,
	ignorelist TEXT
	);
CREATE TABLE warnings_logs (
	wid INT PRIMARY KEY,
	pts INT, 
	uid INT, 
	ip VARCHAR(45), 
	clientid BIGINT,
	issuer VARCHAR(16),
	msg TEXT,
	creation INT(11),
	expiry INT(11),
	agent TEXT
	);
CREATE TABLE server_status (
	server_id INT PRIMARY KEY,
	ip VARCHAR(45),
	port MEDIUMINT,
	class VARCHAR(64),
	last_online INT(11), 
	mypid MEDIUMINT,
	online_players TINYINT(5), 
	max_players TINYINT(5), 
	totaljoins INT, 
	joinssince INT(11)
	);
CREATE TABLE ids (
	name VARCHAR(16) PRIMARY KEY,
	value INT NOT NULL default 0
	);
INSERT INTO `ids` (`name`, `value`) VALUES ('uid', '0'), ('tid', '0'), ('wid', '0'), ('lid', '0'), ('match', '0');

CREATE TABLE iphist (
	ip VARCHAR(45), 
	uid INT
	);
CREATE TABLE kits_slots (
	uid INT PRIMARY KEY, 
	class TEXT,
	kitid INT,
	slot TINYINT(5), 
	value INT,
	name VARCHAR(64)
	);
CREATE TABLE labels (
	lid INT PRIMARY KEY, 
	value VARCHAR(96), 
	approved BOOLEAN NOT NULL DEFAULT FALSE
	);
CREATE TABLE warnings (
	type TINYINT(1), 
	msg TEXT, 
	created INT(11),
	duration INT, 
	name VARCHAR(16), 
	ip VARCHAR(45), 
	uuid CHAR(36), 
	clientid BIGINT
	);
CREATE TABLE channels (
	uid INT, 
	channel TEXT, 
	sublv INT
	);
CREATE TABLE chat (
	id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	creation INT(11),
	src TEXT,
	msg TEXT,
	type INT,
	class INT,
	json TEXT
);
CREATE TABLE inbox (
	msgid INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	uid INT,
	status INT,
	msg TEXT,
	args TEXT
);
CREATE TABLE broadcasts (
	id INT NOT NULL  AUTO_INCREMENT PRIMARY KEY,
	en TEXT
);
CREATE TABLE langs (
	uid INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	priority INT,
	lang TEXT
);
CREATE TABLE friends (
	smalluid INT,
	largeuid INT,
	type INT,
	requested INT,
	direction INT
);
```