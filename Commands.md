
# Commands
All the non file based commands supports the following args
- [sender] - this will return the name of the person who sent the command

- (arg[num]) - this will break the text after the command into arguments  For example if you create a command !test (arg1) (arg2) the usage will be !test example 123

### addcmd

> Example: !addcmd hello Hello World!

- addcmd (name) (text)

### editcmd

> Example: !editcmd hello enabled false

- addalias (command name) (alias)
- enabled (command name) (true|false)
- cost (command name) (int)
- cooldown (command name) (int)
- message (command name) (string)
- permission (command name) (0|1|2|3|4|5)
- file (command name) (true|false)
- cooldowntype (command name) (global|user)
- delete (command name)

### apoints
the admin command for managing the users points
> Example: !apoints add @Ryohei 100

- add (username) (int)
- set (username) (int)
- reset (username)
- rm (username) (int)

### Sound and listsounds
> Example: !sound sound
> Example: !listsounds
- For sounds, simply place the sound.mp3 into the sounds directory
- you can view the sounds with !listsounds, this will return a list of all the sounds
- you play a sound like !sound sound

## Default Bot Module Settings
usage !settings (name)

### Text-to-Speech (TTS) Settings

### tts
!settings tts (setting) (value)

> Example: !settings tts enabled off

- **cooldown** (int): How long to wait before reading the user's next message
- **maxchars** (int): The maximum length of the TTS message before characters are skipped
- **maxint** (int): The maximum number of numbers the TTS should read
- **enabled** (options: chat|cmd|off): Toggle for TTS (chat, command, or off)

### points
!settings points (setting) (value)

> Example: !settings points cooldown 30

- **enabled** (bool): Should a user receive points for sending a chat message
- **cooldown** (int): Time interval before a user can earn more points
- **amount range**: The range of points awarded per chat message

### pointsmultiplier
!settings pointsmultiplier (setting) (value)

> Example: !settings pointsmultiplier vip 1.2

- **enabled**: Whether to apply a points multiplier based on user badges
- **set**
    - **vip** (float)
    - **og** (float)
    - **founder** (float)
    - **subscriber** (float)
    - **mod** (float)
    - **broadcaster** (float) 
