The Rtc(Real time clock) it's a feature created by **Interdpth** to the binary hacking used principally for binary hackers of Pokémon fire red because this don't have a native Rtc system like [Emerald](https://bulbapedia.bulbagarden.net/wiki/Time#Generation_III). The Rtc system made here it's a port of the binary Rtc(the system code is made completely of Assembly language) created by him with minor changes to acomodate it to the decomps.

# **How i can check the current Rtc infos?**

The Rtc stores the current infos in his struct `struct RtcStruct` located in the file _include/main.h_, containing these arguments:

> `u16 year;` The current year of your dispositive                                                                                                                    
> `u8 bytefill;` Unused, but it's still here to have no risk of bug with the system                                                                                                   
> `u8 month;` The current month of your dispositive                                                                                                                  
> `u8 day;` The current day of your dispositive                                                                                                                           
> `u8 bytefill2;` Unused, but it's still here to have no risk of bug with the system                                                                                                     
> `u8 hour;` The current hour of your dispositive                                                                                                                        
> `u8 minute;` The current minute of your dispositive                                                                                                               
> `u8 second;` The current seconds of your dispositive                                                                                                                  

You can use the variable `gRtcLocation` to check all of the struct fields, alternatively you can use the function `GetDNSTimeLapseIsNight` to check directly if it's currently day or night, it returns `TRUE` if it's night or `FALSE` if not.

# **Rtc based events**

I edited the Rtc code to allows it to execute some functions you want based on various periods changes, specifically based on per month, per day, per hour and per minutes. To add any function based on it go to _src/rtc_events.c_ and just add a call to you function in `DoPerMonthBasedEvents`, `DoPerDayBasedEvents`, `DoPerHourBasedEvents` or `DoPerMinuteBasedEvents` respectivelly.