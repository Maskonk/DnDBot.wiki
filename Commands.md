The prefix for the bot is set to . but can be changed in the Bot.py file. The commands are seperated into three categories - General D&D commands, Commands spefic to the Righting Wrongs campaign and Uncategorized utility commands.

Format is:  
AO - are admin only commands, restricted to the list of discord ids in the util.py file.
Command <parameters>, any in [] are optional  
Aliases - other names the command can be called by  
Description  

Commands prefixed with AO are admin only commands, restricted to the list of discord ids in the util.py file.

# General D&D Commands
***


# Righting Wrongs Commands
***
## Next Session
.next_session  
Aliases - next, Next  
Displays the date and time of the next session along with a countdown.  

AO   
.next_session update date [time]  
Aliases - None  
Used to update the date and time of the next session, the date given must be a future date. If no time is given it takes 17:30 as the default. Format for the date and time is dd/mm/yy hh:mm with time being in 24 hour.   
> Example:   
> .next update 07/11/19 17:30
