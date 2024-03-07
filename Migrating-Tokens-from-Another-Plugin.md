Tokens from other plugins can be migrated into NotTokens with 1 command.
`/token migrate (plugin name) (SWAP/ADD/TRANSFER/COPY/NONE)`
This same command can also be used to migrate NotTokens to another plugin.
## Migratable Plugins
* [TokenManager](https://www.spigotmc.org/resources/tokenmanager.8610/)
* [BeastTokens](https://www.spigotmc.org/resources/beasttokens-custom-currency.20806/)
Request any plugin in the [discord server](https://discord.gg/zEsUzwYEx7) to be added to the list. 
Any plugin with a placeholder and commands can be migrated manually with the item-exchange feature. "Manually" meaning players have to withdraw tokens from the other plugin with a command.
## Command Arguments
### Plugin Name
Choose any of the migratable plugins above ^^^ or use "NONE" to stop migration
### Migration Type
I suggest using TRANSFER because no tokens will be deleted, only merged.
* `SWAP`     - Switch NotTokens and external token values.
* `ADD`      - All external tokens are added to NotTokens. There is no modification of token values on the external plugin.
* `TRANSFER` - **RECOMMENDED** All external tokens are moved and added to current NotTokens. There will be no tokens on the external plugin afterward.
* `COPY`     - Previous NotTokens are DELETED and are set the the external plugin's token values. There is no modification of token values on the external plugin.
* `REPLACE`  - Similar to copy, but the token values on the external plugin are removed.
* `NONE`     - Token migration will be canceled. (See below)

Canceling token migration can mess up token values if you are using any other migration type than TRANSFER. Players must join the server for their tokens to be migrated. Any players that join after a migration is canceled will not get their tokens migrated. If you are using TRANSFER, you can simply start the migration again, and no side effects of the cancelation will occur.
## Migrating NotTokens to Another Plugin
The only way to do this is by using the SWAP argument in the migration command. If you already have tokens on your external plugin, you can 
1. Use the TRANSFER argument to first transfer all of the tokens to NotTokens first. After all of the tokens have migrated and combined, use the SWAP argument to move them back.
2. Stop your server. Open the migration.yml file and add the UUIDs of players you don't want to migrate in the `migrated-players` list. It would look something like: `migrated-players: [f9a64d8d-8d75-40ea-9353-f69b5e40e8e8, c4284151-77e5-4a85-9b81-dcd41b9aebd4]`