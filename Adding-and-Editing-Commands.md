# Adding Commands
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


### cooldown and cooldowntype
The bot has the ability to have commands with a global or per user cooldown. 
cooldown means that it applys to all users, while per user applys to just the sender of the command

- Setting the hello command to have a 2 second cooldown `!editcmd cooldown hello 2`
- Setting the hello command to a global cooldown  `!editcmd cooldowntype global`
- Setting the hello command to a per user cooldown `!editcmd cooldowntype user`

- Usage: `!editcmd cooldowntype user`
- Args: [global|cooldown]

### message
Not Required if [File](https://github.com/VaatiTheMinish/Kick-Streaming-Bot/wiki/Adding-and-Editing-Commands-(!editcmd)#file) is set to true
- Usage: `!editcmd message hello hello world!`
- Args: [string]

### enabled
If the command should be enabled or disabled
- Usage `!editcmd enabled hello false`
- Args: [true|false]

### aliases
Any additional commands that should also run the same command 

- Usage: `!editcmd addalias hello helloworld`
- Args: [string]

### file
If the bot should instead run from the commands/ directory instead of the database

- Usage: `!editcmd file hello false`
- Args: [true|false]