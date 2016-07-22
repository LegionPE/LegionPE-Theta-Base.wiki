To investigate the structure of the MySQL database used by this plugin, lines after lines containing `getQuery`, `onPreQuery` or `onPostQuery` have been retrieved through `awk`, and manually filtered to obtain these results:

```php
// onPreQuery
                $r = $db->query("SELECT COUNT(*) AS cnt FROM teams WHERE name={$this->esc($this->teamName)}");
                $result = $db->query("SELECT uid, name, tid, (SELECT type FROM tjrequests WHERE team=$this->tid AND user=users.uid) as type FROM users WHERE name={$this->esc($this->queriedTargetName)}");
                $result = $db->query("SELECT tid, config, (SELECT type FROM tjrequests WHERE team=teams.tid AND user=$this->uid) AS type FROM teams WHERE name={$this->esc($this->teamName)}");
                $r = $mysql->query("SELECT SUM(pts)AS sum, MAX(creation) AS lastwarn FROM warnings_logs WHERE
                        uid=(SELECT uid FROM users WHERE name={$this->esc($this->name)}) or
                        ip={$this->esc($this->ip)} or
                        (clientid = $this->clientId and clientid != -1)");
                $mysql->query("UPDATE server_status SET last_online=unix_timestamp(),online_players=$this->players, totaljoins=totaljoins+$this->newJoins WHERE server_id=$myId;");
//                $db->query($q = $this->getUpdateQuery()); // we need to do more about this!

// onPostQuery
                $db->query("UPDATE users SET tid=$this->tid, teamjoin=unix_timestamp(), teampts=0, teamrank=0 WHERE uid=$this->targetUid");
                $mysqli->query("UPDATE ids SET value=value+1 WHERE name='$this->name'");
                $r = $mysql->query("SELECT ip,port FROM server_status WHERE class=$this->class AND unix_timestamp() - last_online < 5 AND (ip != '$this->myIp' OR port != $this->myPort) ORDER BY max_players-online_players DESC LIMIT 1");
                $result = $db->query("SELECT COUNT(*) + 1 AS rank FROM users WHERE pvp_kills > $this->kills AND (config & $statsPublic) = $statsPublic");

// getQuery
                return "INSERT INTO iphist (ip, uid) VALUES ({$this->esc($this->newIp)}, $this->uid) ON DUPLICATE KEY UPDATE uid=uid";
                return "INSERT INTO kits_slots (uid, class, kitid, slot, value, name) VALUES ($this->uid, $this->class, $this->kitid, $realSize, $this->realSize, ''),($this->uid, $this->class, $this->kitid, $abstractSize, $this->abstractSize, ''),($this->uid, $this->class, $this->kitid, $name, 0, '$this->kitName')";
                return "UPDATE teams SET points = points " . ($this->points > 0 ? "+" : "-") . " $this->points WHERE tid=$this->tid";
                return "UPDATE server_status SET last_online=0 WHERE server_id=" . Settings::$LOCALIZE_ID;
                return "SELECT slot,name,value FROM kits_slots WHERE uid=$this->uid AND kitid=$this->kitid AND class=$this->class";
                return "SELECT lid,value,approved FROM labels WHERE lid={$this->esc($this->name)}";
                return "SELECT type,msg,created,duration FROM warnings WHERE name = '" . $this->name . "' OR ip = '" . $this->ip . "' OR uuid = '" . $this->uuid . "' OR clientid = '" . $this->clientId . "'";
                return "UPDATE users SET warnpts=warnpts+($this->warnPts) WHERE uid=$this->uid";
return "INSERT INTO server_status (server_id, ip, port, class, last_online, mypid, online_players, max_players, totaljoins, joinssince) VALUES ($myId, $myIp, $myPort, $myClass, unix_timestamp(), $myPid, 0, $maxPlayers, 0, unix_timestamp()) ON DUPLICATE KEY UPDATE ip = VALUES(ip), port = $myPort, class = $myClass, last_online = unix_timestamp(), mypid = $myPid, online_players = 0, max_players = $maxPlayers, totaljoins = 0, joinssince = unix_timestamp()";
                return $this->type === JoinTeamQuery::REQUEST_FROM_USER ? "DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->targetUid" : "INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->targetUid, $toUser)";
                return "INSERT INTO channels(uid, channel, sublv) VALUES($this->uid, {$this->esc($this->channel)}, $this->subscriptionLevel)";
                return ($this->type === self::REQUEST_FROM_TEAM) ? "DELETE FROM tjrequests WHERE team=$this->tid AND user=$this->uid" : "INSERT INTO tjrequests (team, user, type) VALUES ($this->tid, $this->uid, $fromUser)";
                return "SELECT teamrank, nicks FROM users WHERE tid=(SELECT tid FROM teams WHERE name={$this->esc($this->name)}) ORDER BY teamrank DESC, teamjoin ASC";
                return "SELECT uid,name,nicks,lastip,status,lastses,authuuid,coins,hash,oldhash,pwprefix,pwlen,registration,laston,ontime,config,(SELECT value FROM labels WHERE lid=users.lid)AS lbl,(SELECT approved FROM labels WHERE lid=users.lid)AS lblappr,lastgrind,rank,warnpts,lastwarn,tid,(SELECT name FROM teams WHERE tid=users.tid)as teamname,teamrank,teamjoin,teampts,ignorelist,email,emailkey,emailauth FROM users WHERE name={$this->esc($this->name)}";
                return "INSERT INTO warnings_logs(wid,uid,ip,clientid,issuer,pts,msg,creation,expiry,agent)VALUES($this->wid,$this->uid,{$this->esc($this->ip)},$this->clientId,{$this->esc($this->issuerName)},$this->points,{$this->esc($this->msg)},$this->creation,$this->expiry,'eu.legionpvp.theta.mysqli')";
                return "UPDATE inbox SET status=" . SaveSinglePlayerQuery::INBOX_READ . " WHERE $condition";
                return "SELECT uid FROM users WHERE name={$this->esc($this->name)}";
                return "INSERT INTO inbox (uid, msg, args) VALUES ($this->uid, {$this->esc($this->msg)}, {$this->esc($this->args)})";
                return "SELECT value+1 AS id FROM ids WHERE name='$this->name' FOR UPDATE";
                return "DELETE FROM channels WHERE uid=$this->uid AND channel={$this->esc($this->channel)}";
                return "INSERT INTO chat(src,msg,type,class,json)VALUES({$this->esc($this->src)},{$this->esc($this->msg)},$this->type,$this->class,{$this->esc($this->data)})";
                return "SELECT * FROM broadcasts WHERE id >= (SELECT FLOOR( MAX(id) * RAND()) FROM broadcasts) + 1 ORDER BY id LIMIT 1";
                return "SELECT IF(smalluid=$this->uid, largeuid, smalluid)AS uid, type,requested,direction,(SELECT name FROM users WHERE uid=IF(friends.smalluid=$this->uid, friends.largeuid, friends.smalluid))AS name FROM friends WHERE smalluid=$this->uid OR largeuid=$this->uid";
                return "SELECT kitid, slot, name, value FROM kits_slots WHERE uid=$this->uid AND class=$this->class";
                return "SELECT pid, id, amplitude, count, expiry FROM purchases WHERE uid=$this->uid AND class=$this->class";
                return "SELECT SUM(online_players)AS online,SUM(max_players)AS max,COUNT(*)AS servers, (SELECT SUM(online_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_online, (SELECT SUM(max_players)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_max, (SELECT COUNT(*)FROM server_status WHERE class=$this->class AND unix_timestamp()-last_online<5)AS class_servers FROM server_status WHERE unix_timestamp()-last_online<5";
                return "SELECT msgid,msg,args FROM inbox WHERE uid=$this->uid AND status=" . self::INBOX_UNREAD;
                $this->query = "UPDATE kits_slots SET name={$this->esc($entry->getName())},value={$entry->getValue()} WHERE uid={$entry->getKit()->uid} AND class=$class AND kitid={$entry->getKit()->kitid} AND slot={$entry->getSlot()}";
                return "UPDATE users SET lid=$this->lid WHERE uid=$this->uid";
                return $this->lastId === null ? ("SELECT json,src,msg FROM chat WHERE (type=" . Hormone::MUTE_CHAT . ") AND unix_timestamp() - unix_timestamp(creation) <= 86400") : "SELECT id,unix_timestamp(creation)AS creation,src,msg,type,class,json FROM chat WHERE id>$this->lastId AND (class=0 OR class=$this->class)";
                return $this->boolean ?
                        "UPDATE teams SET config = config | $this->bit WHERE tid=$this->tid" :
                return "SELECT config FROM teams WHERE tid=$this->tid";
                return "SELECT teams.name AS name, teams.descr AS descr, teams.rules AS rules, teams.req AS req, SUM(users.teampts) + teams.points AS points, SUM(pvp_kills) AS pvp_kills, SUM(pvp_deaths) AS pvp_deaths, AVG(pvp_maxstreak) AS pvp_avgstreak, COUNT(users.tid) AS memscnt FROM teams INNER JOIN users ON teams.tid=users.tid WHERE teams.name={$this->esc($this->name)}";
                return "SELECT teamrank,uid,tid FROM users WHERE name={$this->esc($this->name)}";
                return "SELECT name, points + (SELECT SUM(teampts) FROM users WHERE tid=teams.tid) AS total_points FROM teams ORDER BY total_points DESC LIMIT 5";
                return "UPDATE teams SET $this->column={$this->esc($this->value)} WHERE tid=$this->tid";
                return "SELECT $this->column FROM teams WHERE tid=$this->tid";
                return "SELECT uid,tid,teamrank FROM users WHERE name={$this->esc($this->name)}";
                return "SELECT unix_timestamp()-laston AS offtime,status,status_ip,status_port FROM users WHERE name={$this->esc($this->name)}";
                 return "SELECT ip,port FROM server_status WHERE unix_timestamp()-last_online < 5 AND class=($testFlag | $this->class) $checkPlayers ORDER BY online_players ASC LIMIT 1";
                return "UPDATE users SET hash={$this->esc($this->new, true)}, oldhash='' WHERE uid=$this->uid";
                return "UPDATE users SET status=$this->status WHERE uid=$this->uid";
                return "INSERT INTO warnings VALUES ('" . $this->name . "',
                '" . $this->ip . "',
                " . $this->esc($this->uuid, true) . ",
                " . $this->clientId . ",
                " . $this->type . ",
                " . $this->esc($this->msg) . ",
                " . $this->created . ",
                " . $this->duration . ",
                " . $this->issuer . ")";
                return "SELECT pvp_init,pvp_kills,pvp_deaths,pvp_curstreak,pvp_maxstreak,pvp_kit,battle_kills,battle_deaths,battle_wins,battle_losses," . substr($query, 7); // continues SaveSinglePlayerQuery
                return "SELECT name,pvp_kills,(pvp_kills/users.pvp_deaths)AS kd FROM users WHERE (config & $statsPublic)=$statsPublic ORDER BY " . ($this->kd ? "kd" : "pvp_kills") . " DESC LIMIT 5";
```

From these, we can reverse engineer the structure of the LegionPE database.

These tables can therefore be concluded:

```mysql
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
```
