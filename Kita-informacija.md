### Automatinės taisyklės

Šioje skiltyje aprašytas automatinių taisyklių kūrimas. Apačioje pateikti keli pavyzdžiai kaip juos kurti.
Juos kurti galima naudojant paprastą tekstą arba reguliarias išraiškas (RegEx).  

> Reguliariom išraiškom rašyti galit naudoti įrankį https://regexr.com/.

**Operatoriai**:  
   
A valid regular expression string to match the message.
* `match <regex>`
  
Assign an id/name to the rule. Used in messages and handlers. Not mandatory.
* `id <number/string>`
  
Only execute the rule if the player has specified permission.
* `require perm <permission> [message]`
An optional parameter [message] is the no permission message.
  
If the message matches given regex string it will be ignored. Specify multiple with |
* `ignore string <string/regex|anotherString..>`
  
If the rule triggers on specified event it will be ignored.
* `ignore event <chat/commands/signs/book|item>`
  
A permission to bypass the rule.
* `ignore perm <permission>`
  
Gamemodes to be ignored. Separate by | to add multiple gamemodes.
* `ignore gamemode <survival/creative/adventure/spectator/0/1/2/3>`
  
Rule will ignore the names of the players online. Can degrade performance when having over 100 players.
* `ignore usernames`
  
If chat ignorer is enabled and a rule catches the message, players who ignore the set won't see the message.
* `ignore chatdisplay <setName>`  
  
Worlds the rule will be ineffective on. Separate by | to add multiple worlds.
* `ignore world <world|anotherWorld>`

A valid regular expression used to strip specified characters before the message is checked.
* `before strip <regex>`

A regular expression used to replace characters with other characters before the message is checked.
* `before replace <regex> with <message>`

A string that replaces only the part of the checked message that matches the match.
* `then replace <replacement|replacement2>`
Chosen randomly from the messages divided by `|`

A message that replaces the entire checked message.
* `then rewrite <message|message2>`
Chosen randomly from the messages divided by `|`

(A message used to replace the whole checked message in the specified world only. 
* `then rewritein <world> <message>`
You can use this together with 'rewrite' as a fallback on other worlds. It is possible to add multiple operators in one rule for multiple worlds.

Cancel the player's message from appearing in the chat.
* `then deny` 

Commands to execute as the player. Use {player} to get player name. Divide multiple commands by `|`
* `then command <command|command2|command3>`

Commands to execute as the console. Use {player} to get player name. Divide multiple commands by `|`
* `then console <command|command2|command3>`

Commands sent to be executed on BungeeCord. Divide multiple commands by |
* `then bungeeconsole <command|command2|command3>`

A message that is displayed to the player. TIP: Use | to split message into multiple lines (when \n is not working for you)
* `then warn <message>`

If set, the player will be kicked with optional message.
* `then kick [optionalReason]`

Send a message to all players with specified permission.
* `then notify <permission> <message>` 

Take specified amount of money from the player.
* `then fine <amount>`

If points system is enabled (in settings.yml), give the player specified amount of points.
* then points <set> <amount> 
If you have global warning set, you do not need to specify the <set> if you want to give points to it  

Plays a sound to the player. Example: 'then sound ENTITY_ARROW_HIT_PLAYER, 1.0, 0.1'
* `then sound <bukkitSoundName>, <volume>, <pitch>`

Displays title to the player. Use \n to separate title from subtitle. You do not need to specify subtitle.
* `then title <title\nsubtitle>`

Displays action bar to the player.
* `then actionbar <message>`

Displays boss bar to the player. The plugin navigates you if you do know know what colors or styles are supported.
* `then bossbar <color> <style> <secondsToShow> <message>`

Caught message will be printed in console and saved in rules_log.txt
* `then log`

Launch actions specified in handlers.yml
* handle as <handler_name> 
Current handlers: advertisement, swear, illegal

The plugin supports regex capturing groups and it is possible to refer to them in other operators with $<number>. 
If the $1 is notdisplaying relevant information, try using $0 instead.
- You must add to the group the first part of the regular expression as well!

Variables:
* {message} (The caught message.)
* {permission} (NOTICE: Only in "require permission" operator)

#### Pavyzdžiai: 
```
match (You are being teleported to) (.*)
then rewrite You have been moved to $1. Do /spawn to get back.

match \b(.*)+(cheatas|hackeris|cheatina|cheateris|hackas).*
then warn &0&l&o[&4&l-!-&0&l] &fPamatei žaidėją naudojantį neleistinas modifikacijas? Pranešk su komanda /report <žaidėjo_vardas>

match ^/(pay) (.*) (\d)+(k|K)
then deny
then command $1 $2 $3000

match ^/(pay) (.*) (\d)+(m|M)
then deny
then command $1 $2 $3000000
```