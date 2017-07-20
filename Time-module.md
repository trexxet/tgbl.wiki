# Functions
Name|Decription|Used registers|Return values|Note
----|----------|--------------|-------------|----
tgbl_getSysTime|Get system time (in clock ticks)|AH|CX:DX = number of clock ticks since midnight <br> AL = midnight flag, nonzero if midnight passed since time last read|~18.2 clock ticks per second, 0xFFFF ticks per hour

# Macros
Name|Decription|Arguments|Used registers|Return values|Note
----|----------|---------|--------------|-------------|----
tgblm_sleep|Sleep|milliseconds to sleep|AX, CX, DX||
tgbl_getSysTime|Get system time (in clock ticks)||AH|CX:DX = number of clock ticks since midnight <br> AL = midnight flag, nonzero if midnight passed since time last read|~18.2 clock ticks per second, 0xFFFF ticks per hour
tgblm_saveSysTimeMS|Save system time in word variable|address where to store ticks count (2 bytes)|AH, CX, DX||Excludes hours
tgblm_saveSysTimeHMS|Save system time in dword variable|address where to store ticks count (4 bytes)|AH, CX, DX||Includes hours
tgblm_getDeltaTimeMS|Get number of ticks passed from last system time save|address of ticks count stored (2 bytes)|AH, CX, DX|DX = number of clock ticks since last systime save|Excludes hours
tgblm_getDeltaTimeHMS|Get number of ticks passed from last system time save|address of ticks count stored (4 bytes)|AH, CX, DX|CX:DX = number of clock ticks since last systime save|Includes hours
tgblm_timer|Simple timer implementation|function to call, period (in ticks, ~18.2 ticks per second, 0xFFFF ticks per hour), address of ticks count stored|AH, CX, DX||call X every Y ticks (Y < 0xFFFF)

# Constants
### Time periods in sysclock ticks
Name|Value
----|-----
t_second|18
t_minute|1092
t_hour|65543