The item exchange feature allows an equivalent exchange of tokens and another item. For example, you can deposit diamonds into your token balance and withdraw those diamonds later.
# Configuration Reference
This configuration section is located near the top of the [config.yml](https://github.com/No-Not-Jaden/NotTokensPremium/blob/master/Bukkit/src/main/resources/config.yml) file.
```yaml
# exchange tokens for in-game items or a placeholder
item-exchange:
  # allow players to use the /tokens deposit and /tokens withdraw commands
  enabled: false
  # what item that tokens can be exchanged for
  object: 'DIAMOND'
  # the value of the object - for the default config, one diamond is worth 30 tokens
  # decimals can be used
  value: 30
  # commands to run when giving the object to a player
  # {amount} and {player} can be used
  add-commands: []
  remove-commands: []
  # include the object items in the player's inventory or the object value of the placeholder in the player's balance
  # this will automatically convert the object into tokens if a transaction requires it
  auto-exchange: false
```
# Usage
1. Enable the feature by setting `enabled` to true in the configuration section
2. Set `object` to a [material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) or a placeholder. *Note: if you are using a placeholder, you must have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed.*
3. Set the value of the object. How many tokens is your material or placeholder worth?
4. Add commands to be run when tokens are added or removed. This is optional if you are using a material. If you are using an economy with essentials, an example would be:
```yaml
  # {player} & {amount} or use a placeholder
  remove-commands: ['eco take {player} {amount}']
  add-commands: ['eco give {player} {amount}']
```
5. (optional) change `auto-exchange`. Auto exchange will automatically convert your exchange object into tokens if it is required for a transaction.