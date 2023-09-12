### Adding Commands
`!addcmd hello Hello World`
- this will make the command !hello and it will send "hello world"

# Editing commands

### Cost

- if we would like  the !hello command to cost 10 points the command would be
`!editcmd cost hello 10`

### Permissions 
The permission system works this way: if a user had mod and the vip badge, they will have a permission level of 4, If a user has the vip and og badge they will have the permission level of 2
(in order for the permission to work for the users, they must have tbe badge displayed)
- 0 - Everyone
- 1 - Vip 
- 2 - og
- 2 - founder
- 3 - subscriber
- 4 - moderator
- 5 - broadcaster

If we want the !hello command to be moderator only we would run `!editcmd permission hello 4`


### cooldown
### message
### enabled
### aliases
### file
### cooldowntype
