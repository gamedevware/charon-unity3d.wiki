A length of time.

**Technical name:** Time  
**System number:** 8  
**C\# type:** TimeSpan  
**Uniqueness:** May NOT be checked for uniqueness.  
**Size:** Fixed size: 8 bytes of memory.  
**Default Value:** 00:00:00  
**Formatting:** Formatted as [TimeSpan](https://msdn.microsoft.com/en-us/library/ee372286\(v=vs.110\).aspx#Anchor_0) (.NET).

| Option     | Example     | Value                                                  |
| ---------- | ----------- | ------------------------------------------------------ |
| d.hh:mm:ss | 1.05:10:30  | 1 day 5 hours 10 minutes and 30 seconds                |
| hh:mm:ss   | 02:15:00    | 2 hours 15 minutes 0 seconds                           |
| mm:ss      | 10:05       | 10 minutes 5 seconds                                   |
| ss         | 59          | 59 seconds                                             |
| seconds    | 86400       | 86400 seconds (i.e. 1 day 0 hours 0 minutes 0 seconds) |


### Additional information:

May be assigned to a negative value (e.g. -1.05:10:30)
