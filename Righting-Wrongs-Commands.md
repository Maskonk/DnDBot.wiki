Format is:  
AO - are admin only commands, restricted to the list of discord ids in the util.py file.   
**Command** _parameters_, Command names are in bold, all parameters are in italics, any parameters in [] are optional  
Aliases - other names the command can be called by  
Description  

## Next Session
**.next_session**  
Aliases - next, Next  
Displays the date and time of the next session along with a countdown.  

AO   
**.next_session update** _date [time]_  
Aliases - None  
Used to update the date and time of the next session, the date given must be a future date. If no time is given it takes 17:30 as the default. Format for the date and time is dd/mm/yy hh:mm with time being in 24 hour.   
> Example:   
> .next update 07/11/19 17:30

## Sessions
**.sessions**  
Aliases - played  
Shows the number of sessions in the database.

**.session** _session_number_  
Aliases - None  
Shows the details for a given session number, the number entered must be between 1 and the total number of sessions.