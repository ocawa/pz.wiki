SETTIME <day> <time>
Set the current time by weekday and time of day. Example:
SETTIME MON 13:37

RESCHED
Clear the schedule buffer (or set the terminator back to the beginning, whatever)

SCHED <day>|<time>|<motorval>
This one is simpler and I don’t think we lose anything by choosing this one over the next one besides to having to send a few more bytes. I would rather do this one, but I can do the second one...

SCHED <day>|<time1>|<motorval1>|<time2>|<motorval2>|...<timeN>|<motorvalN>
Day: one of MON, TUE, WED, THU, FRI, SAT, SUN
Time: In military format, such as 13:49, 09:18, 9:18, or 23:11
Motorval: An integer between… 0 and 65535?
Example: SCHED MON|8:13|420|6:11|9999
Prints “OK” without the quotes back to the bluetooth/wifi serial if OK, and “ERR” otherwise.

STEP <motorvalN>
Sends “OK” or “ERR”
