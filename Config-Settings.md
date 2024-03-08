These are all of the settings you can change in the [config.yml](https://github.com/No-Not-Jaden/NotTokensPremium/blob/master/Bukkit/src/main/resources/config.yml) file. 
### [Item Exchange](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Item-Exchange)
Add token value to in-game items! Want to be able to store a big quantity of an item without it taking up chest space?
Go to [this page](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Item-Exchange) for information about the item exchange feature.
### [Number Formatting](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Number-Formatting)
Change how numbers are displayed with NotTokens.
Go to [this page](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Number-Formatting) for information about the number formatting feature.
### [Kill Rewards](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Kill-Rewards)
Reward players for killing entities. Kill rewards are not part of the config.yml file.
Go to [this page](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Kill-Rewards) for information about the kill rewards feature.
### Condense Spam
The `condense-spam` option will stop too many token messages from being sent to players. This is the time in seconds between token messages. This is especially useful if you have [kill rewards](https://github.com/No-Not-Jaden/NotTokensPremium/wiki/Kill-Rewards) set up, and people use mob grinders.
```yaml
# condense the tokens notifications to one message per given seconds
# time in seconds (0 to disable)
condense-spam: 30
```
### Negative Tokens
The `negative-tokens` option controls if players can have negative tokens or not. This doesn't mean that players can transfer their tokens to another account and rack up a huge debt. This only allows the admin commands to make the player's balance go negative.
```yaml
# allow players to have negative tokens
negative-tokens: false
```
### Update Notification
The `update-notification` option controls if a plugin update notification is sent in the console on startup and to admins on join if there is a new version out.
```yaml
# send an update notification on startup and when an admin joins
update-notification: true
```
### Leaderboard Exclusion
The `leaderboard-exclusion` option will exclude certain player names from the /tokens top command.
```yaml
# a list of players that are excluded from /tokens top
# not case-sensitive
leaderboard-exclusion:
  - Not_Jaden
```
## MySQL Database
The `database` configuration section allows you to input details to a MySQL database to store tokens there. If a database is connected, it will override the proxy transferring of tokens. The `migrate-local-data` option will automatically take any tokens stored and put them in the database. The `auto-connect` option will continuously try to connect to a database while the server is running. The `server-id` option is for getting the list of players on your entire server. If you have multiple servers with NotTokens on them, set these to different values in the configs.
```yaml
# MySQL connection - you don't have to change anything if you don't want to use it
# must restart your server for MySQL changes to take effect
database:
  host: localhost
  port: 3306
  database: db
  user: username
  password: pass
  use-ssl: false
  # automatically move data stored locally to the MySQL database when one connects
  migrate-local-data: true
  # automatically try to connect to the database if a connection was lost
  auto-connect: false
  # the id of the server used to get all players on the network
  # this needs to be different for all servers connected to the same database
  server-id: 1
```
### BStats
The `send-bstats` option controls whether information about NotTokens and your server version is being sent to BStats.
```yaml
# send your server statistics with bstats
send-bstats: true
```