AccordéBot supports a list of features elaborated below. Each section is maintained in a separate javascript file. Currently, the available scripts are:
- [Sections `sections.js`](#sections)
- [Guardian `guardian.js`](#guardian---keeper-of-the-key)

***

# Sections
```
hubot section(s) - full section list
hubot section(s) <section> - specific section list
```

## Sections - Full Section List
```
hubot section(s) - full section list
```
Provides the full sectional list in pitch order

## Sections - Specific Section List
```
hubot section(s) <section> - specific section list
```
Provides the section list depending on the `section` provided. Aliases of the section names are hard-coded.

***

# Guardian - Keeper of the Key
```
hubot guardian - keeper of the key
hubot guardian reset - dethrone keeper of the key
hubot guardian set <name> - crown the keeper of the key
```

## Guardian
```
hubot guardian - keeper of the key
```
Reports the current keeper of the key together with the Facebook profile photo using Facebook's API.

## Guardian - Reset
```
hubot guardian reset - dethrone keeper of the key
```
Resets the current keeper of the key, i.e. there will be no guardian after the command.

## Guardian - Set
```
hubot guardian set <name> - crown the keeper of the key
```
Set the current keeper of the key. `<name>` can be either preferred name or any of the recognised aliases of the member.

***

# Who Is
```
hubot who( )is <name> - returns relevant information and facebook picture of queries name
```
Queries the member with either preferred name or recognised aliases of the member. This gives the current section(s) of the member and the Facebook profile photo using Facebook's API.

***

# Users
```
hubot user(s) - full user list with slack IDs
hubot alias(es) - returns a list of the aliases of all slack users
```

## User Slack IDs
```
hubot user(s) - full user list with slack IDs
```
Returns the full slack team user list in the format `<slack name>:<slack id>`

## User Aliases
```
hubot alias(es) - returns a list of the aliases of all slack users
```
Returns the list of alias(es) of each member that is stored in Firebase