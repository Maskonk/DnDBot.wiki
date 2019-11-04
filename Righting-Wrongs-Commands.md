All of the commands spefic to the Righting Wrongs campaign. Command names are in bold and parameters enclosed in <>. Optional parameters are enclosed in square brackets [].
***

## Next Session
### Show the date for the next session.  
**.next_session**  
Aliases: next, Next  
Description:  
Displays the date and time of the next session along with a countdown.  

### Update the date for the next session. Admin only.
**.next_session update** \<date\> \[\<time\>\]  
Aliases: None  
Description:  
Updates the date and time of the next session, the date given must be a future date. If no time is given it takes 17:30 as the default. Format for the date and time is dd/mm/yy hh:mm with time being in 24 hour.   

Example:   
> .next update 07/11/19 17:30

***

## Sessions
### Show the number of sessions so far.
**.sessions**  
Aliases: played  
Description:  
Shows the number of sessions in the database.

### Show the details of a paticular session.
**.session** \<session number\>  
Aliases: None  
Description:  
Shows the details for a given session number, the number entered must be between 1 and the total number of sessions.

### Add a new session. Admin only
**.session add** [\<date\>] [\<notes\>]   
Aliases: None   
Description:  
Adds a new session to the database, if no date is given its takes the date the command was run, if no notes are given the field is left blank. Notes must be enclosed with quotes "" otherwise it sees each word as another parameter and will only store the first word of the notes entered. Please note due to the way this works with discord to add notes you must specify a date.

### Update the notes for a session. Admin only.
**.session update** \<session number\> \<new notes\>   
Aliases: None   
Description:  
Overwrites the existing notes with the given notes. Notes must be enclosed with quotes "" otherwise it sees each word as another parameter and will only store the first word of the notes entered.

***

## Near Total Party Kills (TPKs)
### Show the number of Near TPKs to far.
**.near_tpks**  
Aliases: tpks, neartpks  
Description:  
Shows the number of Near Total Party Kills in the database.

### Show the details of a paticular Near TPK.
**.near_tpk** \<near tpk number\>  
Aliases: tpk, neartpk  
Description:  
Shows the details for a given near tpk number, the number entered must be between 1 and the total number of near tpks.

### Add a new Near TPK. Admin Only
**.near_tpk add** \<session number\> [\<notes\>]  
Aliases: None  
Description:  
Adds a new Near TPK to the database, if no notes are given the field is left blank. Notes must be enclosed with quotes "" otherwise it sees each word as another parameter and will only store the first word of the notes entered.

### Update the notes for a Near TPK. Admin Only
**.near_tpk update** \<near tpk number\> \<notes\>  
Aliases: None  
Description:  
Overwrites the existing notes with the given notes. Notes must be enclosed with quotes "" otherwise it sees each word as another parameter and will only store the first word of the notes entered.

***

## Other commands
### World Anvil.
**.world_anvil**
Aliases: wa, WA, WorldAnvil, Worldanvil, worldanvil  
Description:   
Gives the link to the world anvil page for the campaign lore.

### Calender.
**.calender**
Aliases: None  
Description:  
Gives the link to the calender page for the campaign.