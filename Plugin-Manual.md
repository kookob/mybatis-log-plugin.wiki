# MyBatis Log Plugin
**Features**
- Restore mybatis sql log to original whole sql.
- It will generate executable sql statements with replace ? to the really param value.
- Selected the "Filter" button to filter contents that don't wanna display.
- Selected the "Format Sql" button to format the generate sql statements.
- Select the console sql log and right-click "Restore Sql" menu to restore sql.

![plugin](https://raw.githubusercontent.com/kookob/mybatis-log-plugin/master/snapshot/plugin.jpg)

## Button Features
### Sql Text 
- Restore sql from text.

![plugin](https://raw.githubusercontent.com/kookob/mybatis-log-plugin/master/snapshot/sqltext.png)
### Filter
- Config the prefix string 'Preparing:' and 'Parameters' to custom string.
- Filter contents that don't wanna display.

![plugin](https://raw.githubusercontent.com/kookob/mybatis-log-plugin/master/snapshot/filter.png)
### Format Sql
- Output beautiful formatted sql statements.

![plugin](https://raw.githubusercontent.com/kookob/mybatis-log-plugin/master/snapshot/format.png)
### Rerun
- When the plugin is stopped. This button will enable the plugin.
## Stop
- Stop the plugin and no more filter sql logs.

## Restore Sql(right-click menu)
When the plugin is not enabled, you can select the console sql log and right-click "Restore Sql" menu to restore sql.