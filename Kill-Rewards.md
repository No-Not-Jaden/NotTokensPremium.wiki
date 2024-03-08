Reward tokens for killing entities with the kill rewards feature. All settings for this can be found in the [killrewards.yml](https://github.com/No-Not-Jaden/NotTokensPremium/blob/master/Bukkit/src/main/resources/killrewards.yml) file.
# Usage
## Amount and Rate
The `amount` is how many tokens are rewarded, and `rate` is the rate at which those tokens are rewarded (0.5 -> 50%). For example, an amount of 5 and a rate of 0.2 will give out a reward 20% of the time, and when a reward is given out, 5 tokens are given out.
# Specific Rewards
First, set `enabled` to true to enable the feature. If you want the same rewards to be given out for every entity killed, set the `enabled` option under `all-mobs` to true. Any listed mobs below `all-mobs` will override the all-mob rate, so if you don't want different rewards, delete everything after the amount and rate under all-mobs.
```yaml
all-mobs:
  enabled: true
  amount: 1 # 1 token if rewarded
  rate: 0.1 # 0.1 is a 10% reward chance
```
If you want specific rewards for different mobs, you can add the entity name as a configuration section, and their amount and rate below it. See below for an example.
```yaml
# manually adding mobs overrides all-mobs rate and amount
zombie: # entity type from https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html
  amount: 1
  rate: 0.1
```