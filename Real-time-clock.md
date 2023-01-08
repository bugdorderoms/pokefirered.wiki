The Rtc(Real time clock) it's a feature created by **Interdpth** to the binary hacking used principally for binary hackers of Pokémon fire red because this don't have a native Rtc system like Emerald. The Rtc system made here it's a port of the binary Rtc(the system code is made completely of Assembly language, i don't know how to make this in C '-') created by him with minor changes to acomodate it to the decomps.

* **How i can check the current Rtc infos?**
The Rtc stores the current infos in his struct `struct RtcStruct` located in the file _include/main.h_, containing these arguments:

> `u16 year;` The current year of your dispositive                                                                                                                    
> `u8 bytefill;` Unused, but it's still here to have no risk of bug                                                                                                    
> `u8 month;` The current month of your dispositive                                                                                                                  
> `u8 day;` The current day of your dispositive                                                                                                                           
> `u8 bytefill2;` Unused, but it's still here to have no risk of bug                                                                                                     
> `u8 hour;` The current hour of your dispositive                                                                                                                        
> `u8 minute;` The current minute of your dispositive                                                                                                               
> `u8 second;` The current seconds of your dispositive                                                                                                                  

You can use the variable `gRtcLocation` to check all of the struct fields, alternatively you can use the function `GetDNSTimeLapseIsNight` that returns `TRUE` if it's night or `FALSE` if not useful to check directly if it's currently day or night