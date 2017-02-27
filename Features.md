AccordéBot supports a list of features elaborated below. Each section is maintained in a separate javascript file. Currently, the available scripts are:
- [Sections `sections.js`](#sections)
  - [full section list](#sections---full-section-list)
  - [specific section list](#sections---specific-section-list)
- [Guardian `guardian.js`](#guardian---keeper-of-the-key)
  - [guardian](#guardian)
  - [reset](#guardian---reset)
  - [set](#guardian---set)
- [Users `users.js`](#users)
  - [who is](#users---who-is)
  - [slack id](#users---slack-ids)
  - [alias](#users---aliases)
- [Roles `roles.js`](#roles)
  - [roles](#roles)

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
Provides the full sectional list in pitch order. The sections are maintained in Firebase.

## Sections - Specific Section List
```
hubot section(s) <section> - specific section list
```
Provides the section list depending on the `section` provided. Aliases of the section names are hard-coded whereas the sections itself are maintained in Firebase.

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
Reports the current keeper of the key together with the Facebook profile photo using Facebook's API. The guardian is maintained pulled from Redis.

## Guardian - Reset
```
hubot guardian reset - dethrone keeper of the key
```
Resets the current keeper of the key, i.e. there will be no guardian after the command. Both the entries in Firebase `roles` and Redis will be removed.

## Guardian - Set
```
hubot guardian set <name> - crown the keeper of the key
```
Set the current keeper of the key. `<name>` can be either preferred name or any of the recognised aliases of the member. Both Firebase `roles` and Redis will have updated guardian entries from this command.

***

# Users
```
hubot who( )is <name> - returns relevant information and facebook picture of queries name
hubot user(s) - full user list with slack IDs
hubot alias(es) - returns a list of the aliases of all slack users
```

## Users - Who Is
```
hubot who( )is <name> - returns relevant information and facebook picture of queries name
```
Queries the member with either preferred name or recognised aliases of the member. This gives the current section(s) of the member and the Facebook profile photo using Facebook's API.

## Users - Slack IDs
```
hubot user(s) - full user list with slack IDs
```
Returns the full slack team user list in the format `<slack name>:<slack id>` obtained from Slack's API.

## Users - Aliases
```
hubot alias(es) - returns a list of the aliases of all slack users
```
Returns the list of alias(es) of each member that is stored in Firebase

***

# Roles
```
hubot roles - list available roles and their respsective users
```
Returns the list of available roles and the respective users for each role. Roles will not be shown if the role is empty. Roles are maintained in Firebase.