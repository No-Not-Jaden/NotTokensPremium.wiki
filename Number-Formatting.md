Number formatting allows you to customize how numbers are displayed with NotTokens
# Configuration Reference
```yaml
# formatting of large numbers
number-formatting:
  # Same as EssentialsX config
  # For 1.234,50 use de-DE
  # For 1,234.50 use en-US
  # For 1'234,50 use fr-ch
  format-locale: en-US
  # pattern for currency to be displayed - symbols are only placeholders, if you want to change the symbols, change format-locale
  pattern: '#,###.##'
  use-divisions: true
  # makes the number smaller and adds a suffix ex: 1000 = 1K | 1234 = 1.23K | 5467900 = 5.47M
  divisions:
    # the division and suffix
    1000: K
    1000000: M
    1000000000: B
    1000000000000: T
```
See [config.yml](https://github.com/No-Not-Jaden/NotTokensPremium/blob/master/Bukkit/src/main/resources/config.ymll) for the most updated options.
# Options
## Format Locale
Counties have different formats of displaying numbers with a thousands place and decimals. The default is set to the United States. Changing this to your format allows players to use that format when entering numbers and that format will be displayed in messages. To find your format, look at [this list](https://appmakers.dev/bcp-47-language-codes-list/).
```yaml
  # For 1.234,50 use de-DE
  # For 1,234.50 use en-US
  # For 1'234,50 use fr-ch
  format-locale: en-US
```
## Pattern
The pattern represents how the *digits* get displayed. Use `,` to separate the thousands place and `.` to separate the decimals. These symbols must be used. To change the currency symbols in-game, change the format locale. You can use this to change the amount of decimals or remove the thousands separator all together. For more information on what each symbol does, look at [this guide](https://cldr.unicode.org/translation/number-currency-formats/number-and-currency-patterns).
```yaml
  pattern: '#,###.##'
```
## Divisions
Divisions reduce the size of large numbers. Instead of 6,223,566,874.23 being displayed, 6.22B would be displayed with the default config. This feature is enabled by default. To disable it, change the `use-divisions` option to false. The amount of decimals shown can be changed by modifying the pattern described above. To customize the divisions, the format is `(number representation): (text representation)`. 
```yaml
  use-divisions: true
  # makes the number smaller and adds a suffix ex: 1000 = 1K | 1234 = 1.23K | 5467900 = 5.47M
  divisions:
    # the division and suffix
    1000: K
    1000000: M
    1000000000: B
    1000000000000: T
```