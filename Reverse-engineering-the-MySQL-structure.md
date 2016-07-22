To investigate the structure of the MySQL database used by this plugin, lines after lines containing `getQuery`, `onPreQuery` or `onPostQuery` have been retrieved through `awk`, and manually filtered to obtain these results:

```sql
-- onPreQuery
SELECT COUNT(*) AS cnt FROM teams WHERE name={$this->esc($this->teamName)}
SELECT uid, name, tid, (SELECT type FROM tjrequests WHERE team=$this->tid AND user=users.uid) as type FROM users WHERE name={$this->esc($this->queriedTargetName)}
SELECT tid, config, (SELECT type FROM tjrequests WHERE team=teams.tid AND user=$this->uid) AS type FROM teams WHERE name={$this->esc($this->teamName)}
SELECT SUM(pts)AS sum, MAX(creation) AS lastwarn FROM warnings_logs WHERE uid=(SELECT uid FROM users WHERE name={$this->esc($this->name)}) OR ip={$this->esc($this->ip)} OR (clientid = $this->clientId and clientid != -1)
UPDATE server_status SET last_online=unix_timestamp(),online_players=$this->players, totaljoins=totaljoins+$this->newJoins WHERE server_id=$myId
-- we need to do more about SaveSinglePlayerQuery!

-- onPostQuery
UPDATE users SET tid=$this->tid, teamjoin=unix_timestamp(), teampts=0, teamrank=0 WHERE uid=$this->targetUid
UPDATE ids SET value=value+1 WHERE name='$this->name'
SELECT ip,port FROM server_status WHERE class=$this->class AND unix_timestamp() - last_online < 5 AND (ip != '$this->myIp' OR port != $this->myPort) ORDER BY max_players-online_players DESC LIMIT 1
SELECT COUNT(*) + 1 AS rank FROM users WHERE pvp_kills > $this->kills AND (config & $statsPublic) = $statsPublic

-- getQuery
INSERT INTO iphist (ip, uid) VALUES ({$this->esc($this->newIp)}, $this->uid) ON DUPLICATE KEY UPDATE uid=uid
INSERT INTO kits_slots (uid, class, kitid, slot, value, name) VALUES ($this->uid, $this->class, $this->kitid, $realSize, $this->realSize, ''),($this->uid, $this->class, $this->kitid, $abstractSize, $this->abstractSize, ''),($this->uid, $this->class, $this->kitid, $name, 0, '$this->kitName')
UPDATE teams SET points = points " . ($this->points > 0 ? "+" : "-") . " $this->points WHERE tid=$this->tid
UPDATE server_status SET last_online=0 WHERE server_id={Settings::$LOCALIZE_ID}
SELECT slot,name,value FROM kits_slots WHERE uid=$this->uid AND kitid=$this->kitid AND class=$this->class
SELECT lid,value,approved FROM labels WHERE lid={$this->esc($this->name)}
SELECT type,msg,created,duration FROM warnings WHERE name = '$this->name' OR ip = '$this->ip' OR uuid = '$this->uuid' OR clientid = '$this->clientId'
UPDATE users SET warnpts=warnpts+($this->warnPts) WHERE uid=$this->uid
INSERT INTO server_status (server_id, ip, port, class, last_online, mypid, online_players, max_players, totaljoins, joinssince) VALUES ($myId, $myIp, $myPort, $myClass, unix_timestamp(), $myPid, 0, $maxPlayers, 0, unix_timestamp()) ON DUPLICATE KEY UPDATE ip = VALUES(ip), port = $myPort, class = $myClass, last_online = unix_timestamp(), mypid = $myPid, online_players = 0, max_players = $maxPlayers, totaljoins = 0, joinssince = unix_timestamp()
DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->targetUid
INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->targetUid, $toUser)
INSERT INTO channels(uid, channel, sublv) VALUES($this->uid, {$this->esc($this->channel)}, $this->subscriptionLevel)
DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->uid
INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->uid, $fromUser)
SELECT teamrank, nicks FROM users WHERE tid=(SELECT tid FROM teams WHERE name={$this->esc($this->name)}) ORDER BY teamrank DESC, teamjoin ASC
SELECT uid,name,nicks,lastip,status,lastses,authuuid,coins,hash,oldhash,pwprefix,pwlen,registration,laston,ontime,config,(SELECT value FROM labels WHERE lid=users.lid)AS lbl,(SELECT approved FROM labels WHERE lid=users.lid)AS lblappr,lastgrind,rank,warnpts,lastwarn,tid,(SELECT name FROM teams WHERE tid=users.tid)as teamname,teamrank,teamjoin,teampts,ignorelist,email,emailkey,emailauth FROM users WHERE name={$this->esc($this->name)}
INSERT INTO warnings_logs(wid,uid,ip,clientid,issuer,pts,msg,creation,expiry,agent)VALUES($this->wid,$this->uid,{$this->esc($this->ip)},$this->clientId,{$this->esc($this->issuerName)},$this->points,{$this->esc($this->msg)},$this->creation,$this->expiry,'eu.legionpvp.theta.mysqli')
UPDATE inbox SET status={SaveSinglePlayerQuery::INBOX_READ} WHERE $condition
SELECT uid FROM users WHERE name={$this->esc($this->name)}
INSERT INTO inbox (uid, msg, args) VALUES ($this->uid, {$this->esc($this->msg)}, {$this->esc($this->args)})
SELECT value+1 AS id FROM ids WHERE name='$this->name' FOR UPDATE
DELETE FROM channels WHERE uid=$this->uid AND channel={$this->esc($this->channel)}
INSERT INTO chat(src,msg,type,class,json)VALUES({$this->esc($this->src)},{$this->esc($this->msg)},$this->type,$this->class,{$this->esc($this->data)})
SELECT * FROM broadcasts WHERE id >= (SELECT FLOOR( MAX(id) * RAND()) FROM broadcasts) + 1 ORDER BY id LIMIT 1
SELECT IF(smalluid=$this->uid, largeuid, smalluid)AS uid, type,requested,direction,(SELECT name FROM users WHERE uid=IF(friends.smalluid=$this->uid, friends.largeuid, friends.smalluid))AS name FROM friends WHERE smalluid=$this->uid OR largeuid=$this->uid
SELECT kitid, slot, name, value FROM kits_slots WHERE uid=$this->uid AND class=$this->class
SELECT pid, id, amplitude, count, expiry FROM purchases WHERE uid=$this->uid AND class=$this->class
SELECT SUM(online_players)AS online,SUM(max_players)AS max,COUNT(*)AS servers, (SELECT SUM(online_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_online, (SELECT SUM(max_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_max, (SELECT COUNT(*)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_servers FROM server_status WHERE unix_timestamp()-last_online<5
SELECT msgid,msg,args FROM inbox WHERE uid=$this->uid AND status={self::INBOX_UNREAD}
UPDATE kits_slots SET name={$this->esc($entry->getName())},value={$entry->getValue()} WHERE uid={$entry->getKit()->uid} AND class=$class AND kitid={$entry->getKit()->kitid} AND slot={$entry->getSlot()}
UPDATE users SET lid=$this->lid WHERE uid=$this->uid
SELECT json,src,msg FROM chat WHERE (type={Hormone::MUTE_CHAT}) AND unix_timestamp() - unix_timestamp(creation) <= 86400
SELECT id,unix_timestamp(creation)AS creation,src,msg,type,class,json FROM chat WHERE id>$this->lastId AND (class=0 OR class=$this->class)
UPDATE teams SET config = config | $this->bit WHERE tid=$this->tid
SELECT config FROM teams WHERE tid=$this->tid
SELECT teams.name AS name, teams.descr AS descr, teams.rules AS rules, teams.req AS req, SUM(users.teampts) + teams.points AS points, SUM(pvp_kills) AS pvp_kills, SUM(pvp_deaths) AS pvp_deaths, AVG(pvp_maxstreak) AS pvp_avgstreak, COUNT(users.tid) AS memscnt FROM teams INNER JOIN users ON teams.tid=users.tid WHERE teams.name={$this->esc($this->name)}
SELECT teamrank,uid,tid FROM users WHERE name={$this->esc($this->name)}
SELECT name, points + (SELECT SUM(teampts) FROM users WHERE tid=teams.tid) AS total_points FROM teams ORDER BY total_points DESC LIMIT 5
UPDATE teams SET $this->column={$this->esc($this->value)} WHERE tid=$this->tid
SELECT $this->column FROM teams WHERE tid=$this->tid
SELECT uid,tid,teamrank FROM users WHERE name={$this->esc($this->name)}
SELECT unix_timestamp()-laston AS offtime,status,status_ip,status_port FROM users WHERE name={$this->esc($this->name)}
SELECT ip,port FROM server_status WHERE unix_timestamp()-last_online < 5 AND class=($testFlag | $this->class) $checkPlayers ORDER BY online_players ASC LIMIT 1
UPDATE users SET hash={$this->esc($this->new, true)}, oldhash='' WHERE uid=$this->uid
UPDATE users SET status=$this->status WHERE uid=$this->uid
INSERT INTO warnings VALUES ('{$this->name}', '{$this->ip}', {$this->esc($this->uuid, true)}, {$this->clientId}, {$this->type}, {$this->esc($this->msg)}, {$this->created}, {$this->duration}, {$this->issuer})
SELECT pvp_init,pvp_kills,pvp_deaths,pvp_curstreak,pvp_maxstreak,pvp_kit,battle_kills,battle_deaths,battle_wins,battle_losses -- continues SaveSinglePlayerQuery
SELECT name,pvp_kills,(pvp_kills/users.pvp_deaths)AS kd FROM users WHERE (config & $statsPublic)=$statsPublic ORDER BY {($this->kd ? "kd" : "pvp_kills")} DESC LIMIT 5
```

Sorted:

```sql
DELETE FROM channels WHERE uid=$this->uid AND channel={$this->esc($this->channel)}
DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->targetUid
DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->uid
INSERT INTO channels(uid, channel, sublv) VALUES($this->uid, {$this->esc($this->channel)}, $this->subscriptionLevel)
INSERT INTO chat(src,msg,type,class,json)VALUES({$this->esc($this->src)},{$this->esc($this->msg)},$this->type,$this->class,{$this->esc($this->data)})
INSERT INTO inbox (uid, msg, args) VALUES ($this->uid, {$this->esc($this->msg)}, {$this->esc($this->args)})
INSERT INTO iphist (ip, uid) VALUES ({$this->esc($this->newIp)}, $this->uid) ON DUPLICATE KEY UPDATE uid=uid
INSERT INTO kits_slots (uid, class, kitid, slot, value, name) VALUES ($this->uid, $this->class, $this->kitid, $realSize, $this->realSize, ''),($this->uid, $this->class, $this->kitid, $abstractSize, $this->abstractSize, ''),($this->uid, $this->class, $this->kitid, $name, 0, '$this->kitName')
INSERT INTO server_status (server_id, ip, port, class, last_online, mypid, online_players, max_players, totaljoins, joinssince) VALUES ($myId, $myIp, $myPort, $myClass, unix_timestamp(), $myPid, 0, $maxPlayers, 0, unix_timestamp()) ON DUPLICATE KEY UPDATE ip = VALUES(ip), port = $myPort, class = $myClass, last_online = unix_timestamp(), mypid = $myPid, online_players = 0, max_players = $maxPlayers, totaljoins = 0, joinssince = unix_timestamp()
INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->targetUid, $toUser)
INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->uid, $fromUser)
INSERT INTO warnings VALUES ('{$this->name}', '{$this->ip}', {$this->esc($this->uuid, true)}, {$this->clientId}, {$this->type}, {$this->esc($this->msg)}, {$this->created}, {$this->duration}, {$this->issuer})
INSERT INTO warnings_logs(wid,uid,ip,clientid,issuer,pts,msg,creation,expiry,agent)VALUES($this->wid,$this->uid,{$this->esc($this->ip)},$this->clientId,{$this->esc($this->issuerName)},$this->points,{$this->esc($this->msg)},$this->creation,$this->expiry,'eu.legionpvp.theta.mysqli')
SELECT $this->column FROM teams WHERE tid=$this->tid
SELECT * FROM broadcasts WHERE id >= (SELECT FLOOR( MAX(id) * RAND()) FROM broadcasts) + 1 ORDER BY id LIMIT 1
SELECT COUNT(*) + 1 AS rank FROM users WHERE pvp_kills > $this->kills AND (config & $statsPublic) = $statsPublic
SELECT COUNT(*) AS cnt FROM teams WHERE name={$this->esc($this->teamName)}
SELECT IF(smalluid=$this->uid, largeuid, smalluid)AS uid, type,requested,direction,(SELECT name FROM users WHERE uid=IF(friends.smalluid=$this->uid, friends.largeuid, friends.smalluid))AS name FROM friends WHERE smalluid=$this->uid OR largeuid=$this->uid
SELECT SUM(online_players)AS online,SUM(max_players)AS max,COUNT(*)AS servers, (SELECT SUM(online_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_online, (SELECT SUM(max_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_max, (SELECT COUNT(*)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_servers FROM server_status WHERE unix_timestamp()-last_online<5
SELECT SUM(pts)AS sum, MAX(creation) AS lastwarn FROM warnings_logs WHERE uid=(SELECT uid FROM users WHERE name={$this->esc($this->name)}) OR ip={$this->esc($this->ip)} OR (clientid = $this->clientId and clientid != -1)
SELECT config FROM teams WHERE tid=$this->tid
SELECT id,unix_timestamp(creation)AS creation,src,msg,type,class,json FROM chat WHERE id>$this->lastId AND (class=0 OR class=$this->class)
SELECT ip,port FROM server_status WHERE class=$this->class AND unix_timestamp() - last_online < 5 AND (ip != '$this->myIp' OR port != $this->myPort) ORDER BY max_players-online_players DESC LIMIT 1
SELECT ip,port FROM server_status WHERE unix_timestamp()-last_online < 5 AND class=($testFlag | $this->class) $checkPlayers ORDER BY online_players ASC LIMIT 1
SELECT json,src,msg FROM chat WHERE (type={Hormone::MUTE_CHAT}) AND unix_timestamp() - unix_timestamp(creation) <= 86400
SELECT kitid, slot, name, value FROM kits_slots WHERE uid=$this->uid AND class=$this->class
SELECT lid,value,approved FROM labels WHERE lid={$this->esc($this->name)}
SELECT msgid,msg,args FROM inbox WHERE uid=$this->uid AND status={self::INBOX_UNREAD}
SELECT name, points + (SELECT SUM(teampts) FROM users WHERE tid=teams.tid) AS total_points FROM teams ORDER BY total_points DESC LIMIT 5
SELECT name,pvp_kills,(pvp_kills/users.pvp_deaths)AS kd FROM users WHERE (config & $statsPublic)=$statsPublic ORDER BY {($this->kd ? "kd" : "pvp_kills")} DESC LIMIT 5
SELECT pid, id, amplitude, count, expiry FROM purchases WHERE uid=$this->uid AND class=$this->class
SELECT pvp_init,pvp_kills,pvp_deaths,pvp_curstreak,pvp_maxstreak,pvp_kit,battle_kills,battle_deaths,battle_wins,battle_losses -- continues SaveSinglePlayerQuery
SELECT slot,name,value FROM kits_slots WHERE uid=$this->uid AND kitid=$this->kitid AND class=$this->class
SELECT teamrank, nicks FROM users WHERE tid=(SELECT tid FROM teams WHERE name={$this->esc($this->name)}) ORDER BY teamrank DESC, teamjoin ASC
SELECT teamrank,uid,tid FROM users WHERE name={$this->esc($this->name)}
SELECT teams.name AS name, teams.descr AS descr, teams.rules AS rules, teams.req AS req, SUM(users.teampts) + teams.points AS points, SUM(pvp_kills) AS pvp_kills, SUM(pvp_deaths) AS pvp_deaths, AVG(pvp_maxstreak) AS pvp_avgstreak, COUNT(users.tid) AS memscnt FROM teams INNER JOIN users ON teams.tid=users.tid WHERE teams.name={$this->esc($this->name)}
SELECT tid, config, (SELECT type FROM tjrequests WHERE team=teams.tid AND user=$this->uid) AS type FROM teams WHERE name={$this->esc($this->teamName)}
SELECT type,msg,created,duration FROM warnings WHERE name = '$this->name' OR ip = '$this->ip' OR uuid = '$this->uuid' OR clientid = '$this->clientId'
SELECT uid FROM users WHERE name={$this->esc($this->name)}
SELECT uid, name, tid, (SELECT type FROM tjrequests WHERE team=$this->tid AND user=users.uid) as type FROM users WHERE name={$this->esc($this->queriedTargetName)}
SELECT uid,name,nicks,lastip,status,lastses,authuuid,coins,hash,oldhash,pwprefix,pwlen,registration,laston,ontime,config,(SELECT value FROM labels WHERE lid=users.lid)AS lbl,(SELECT approved FROM labels WHERE lid=users.lid)AS lblappr,lastgrind,rank,warnpts,lastwarn,tid,(SELECT name FROM teams WHERE tid=users.tid)as teamname,teamrank,teamjoin,teampts,ignorelist,email,emailkey,emailauth FROM users WHERE name={$this->esc($this->name)}
SELECT uid,tid,teamrank FROM users WHERE name={$this->esc($this->name)}
SELECT unix_timestamp()-laston AS offtime,status,status_ip,status_port FROM users WHERE name={$this->esc($this->name)}
SELECT value+1 AS id FROM ids WHERE name='$this->name' FOR UPDATE
UPDATE ids SET value=value+1 WHERE name='$this->name'
UPDATE inbox SET status={SaveSinglePlayerQuery::INBOX_READ} WHERE $condition
UPDATE kits_slots SET name={$this->esc($entry->getName())},value={$entry->getValue()} WHERE uid={$entry->getKit()->uid} AND class=$class AND kitid={$entry->getKit()->kitid} AND slot={$entry->getSlot()}
UPDATE server_status SET last_online=0 WHERE server_id={Settings::$LOCALIZE_ID}
UPDATE server_status SET last_online=unix_timestamp(),online_players=$this->players, totaljoins=totaljoins+$this->newJoins WHERE server_id=$myId
UPDATE teams SET $this->column={$this->esc($this->value)} WHERE tid=$this->tid
UPDATE teams SET config = config | $this->bit WHERE tid=$this->tid
UPDATE teams SET points = points " . ($this->points > 0 ? "+" : "-") . " $this->points WHERE tid=$this->tid
UPDATE users SET hash={$this->esc($this->new, true)}, oldhash='' WHERE uid=$this->uid
UPDATE users SET lid=$this->lid WHERE uid=$this->uid
UPDATE users SET status=$this->status WHERE uid=$this->uid
UPDATE users SET tid=$this->tid, teamjoin=unix_timestamp(), teampts=0, teamrank=0 WHERE uid=$this->targetUid
UPDATE users SET warnpts=warnpts+($this->warnPts) WHERE uid=$this->uid
```

From these, we can reverse engineer the structure of the LegionPE database.

These tables can therefore be concluded:

```sql
CREATE TABLE teams (name)
CREATE TABLE tjrequests (team, user, type)
CREATE TABLE users (uid, name, tid, config, teamjoin, teampts, teamrank, warnpts, nicks)
CREATE TABLE warnings_logs (pts, creation, uid, ip, clientid)
CREATE TABLE server_status (server_id, ip, port, class, last_online, mypid, online_players, max_players, totaljoins, joinssince)
CREATE TABLE ids (name, value)
CREATE TABLE iphist (ip, uid)
CREATE TABLE kits_slots (uid, class, kitid, slot, value, name)
CREATE TABLE labels (lid, value, approved)
CREATE TABLE warnings (type, msg, created, duration, name, ip, uuid, clientid)
CREATE TABLE channels (uid, channel, sublv)
-- to be continued
```

Pay extra attention to INSERT queries