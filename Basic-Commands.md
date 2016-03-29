## Projects Commands
### Show projects
Shows a list of available projects. Can optionally filter projects by name.
```
perspective> show projects
perspective> show projects --name one,two,three
```
## Instances Commands

## Images Commands

## Misc Commands
### Set
Sets value for [filter or setting](Filters-and-Settings). Value can optionally contain multiple comma separated strings.
```
perspective> set some_name = value1,value2,value3
```
### Unset
Unsets previously set value for filter or setting.
```
perspective> unset some_name
```
### Help
Shows help information for specified command or a list of available commands.
```
perspective> help
perspective> help show projects
```
### Version
Shows shell version.
```
perspective> version
```