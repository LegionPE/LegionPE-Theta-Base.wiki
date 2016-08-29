This script will prepare your database for LegionPE-Theta-Base library needs. Note that this script isn't original and was made by "Reverse engineering the MySQL structure" method

```sql
CREATE TABLE teams (
	tid INT PRIMARY KEY , 
	name VARCHAR(32), # TODO 
	config INT, # TODO 
	points INT
	);
CREATE TABLE tjrequests (
	team INT, 
	user VARCHAR(36), # uuid? or is it uid?
	type TINYINT(1) # fromUser = 2, fromUser = 1, direct = 3
	);
CREATE TABLE users (
	uid INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	name CHAR(16) NOT NULL UNIQUE,
	tid INT, 
	lid INT,
	config INT, 
	teamjoin INT(11), # UNIX_TIMESTAMP 
	teampts INT, 
	teamrank INT, 
	warnpts INT, 
	nicks TEXT, # TODO 
	hash VARCHAR(128),
	oldhash VARCHAR(128), # I assume it has the same length
	status TINYINT(1) default 0,
	status_ip CHAR(45),
	status_port MEDIUMINT,
	lastip CHAR(45),
	lastses INT(11), # UNIX_TIMESTAMP
	authuuid VARCHAR(36),
	coins INT,
	pwprefix TEXT,
	pwlen INT,
	registration INT(11), # UNIX_TIMESTAMP
	laston INT(11), # UNIX_TIMESTAMP
	ontime INT(11), # UNIX_TIMESTAMP
	lastgrind INT(11), # UNIX_TIMESTAMP,
	lastwarn INT,
	skin1 TEXT,
	skin2 TEXT,
	rank INT(11),
	email VARCHAR(256),
	emailkey TEXT, # TODO
	emailauth INT, # TODO
	ignorelist TEXT # TODO
	);
CREATE TABLE warnings_logs (
	wid INT,
	pts INT, 
	uid INT, 
	ip CHAR(45), 
	clientid INT,
	issuer CHAR(16),
	msg TEXT,
	creation INT(11), # UNIX_TIMESTAMP
	expiry INT(11), # UNIX_TIMESTAMP,
	agent TEXT # Example: 'eu.legionpvp.theta.mysqli' # TODO
	);
CREATE TABLE server_status (
	server_id INT PRIMARY KEY, # id given in config, from default value I assume they all are integers
	ip CHAR(45),
	port MEDIUMINT, # Port range 0 - 65535, it's unsigned 16-bit integer
	class VARCHAR(64), # hub, spleef, turwars ...
	last_online INT(11), # UNIX_TIMESTAMP, 
	mypid MEDIUMINT, # Maximum default: 32768, SMALLINT unsigned maximum is = 65535, however unsigned min = 32767
	online_players TINYINT(5), 
	max_players TINYINT(5), 
	totaljoins INT, 
	joinssince INT(11) # UNIX_TIMESTAMP
	);
CREATE TABLE ids (
	name CHAR(16) PRIMARY KEY, # uid, tid, wid, lid, match
	value INT NOT NULL default 0
	);
INSERT INTO `ids` (`name`, `value`) VALUES ('uid', '0'), ('tid', '0'), ('wid', '0'), ('lid', '0'), ('match', '0');

CREATE TABLE iphist (
	ip CHAR(45), 
	uid INT
	);
CREATE TABLE kits_slots (
	uid INT PRIMARY KEY , 
	class TEXT, # TODO 
	kitid INT,
	slot TINYINT(5), 
	value INT,
	name VARCHAR(64)
	);
CREATE TABLE labels (
	lid INT PRIMARY KEY, 
	value VARCHAR(96), 
	approved TINYINT(1)
	);
CREATE TABLE warnings (
	type TINYINT(1), 
	msg TEXT, 
	created INT(11), # UNIX_TIMESTAMP 
	duration INT, 
	name VARCHAR(16), 
	ip VARCHAR(45), 
	uuid CHAR(36), 
	clientid INT
	);
CREATE TABLE channels (
	uid INT, 
	channel TEXT, 
	sublv INT
	);
CREATE TABLE chat ( # TODO
	id INT,
	creation INT(11), # UNIX_TIMESTAMP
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
	args TEXT # TODO
);
CREATE TABLE broadcasts (
	id INT NOT NULL  AUTO_INCREMENT PRIMARY KEY,
	en TEXT
);
CREATE TABLE langs (
	uid INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
	priority INT,
	lang TEXT # TODO
);
CREATE TABLE friends (
	smalluid INT,
	largeuid INT,
	type INT,
	requested INT,
	direction INT
);
```