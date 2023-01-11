The Dns(Day and night) system was one of the most ancient feature of GF, introduced in the Gen2 games and all subsequent games of the saga. except for the Gen3 games that don't use this system even Pokémon emerald having a native Rtc(Real time clock), but for Pokémon fire red it's worse since they don't have a native Rtc because to be similar to the Gen1 of games. The Dns of this repo is a port of [**Samu/Xhyzi**'s Dns](https://github.com/Xhyzi/pokeemerald/tree/day-and-night) for the Pokémon emerald decomps, using the [Rtc](https://github.com/bugdorderoms/pokefirered/wiki/Real-time-clock) of this repo.

# **Configuration**

the system was written to be configurable and adaptable to its various needs. In _include/dns.h_ you can change `USE_DNS_IN_BATTLE` and `LIT_UP_WINDOWS` to `TRUE` or `FALSE` so the system can affects or not the battle, and can or not lit up the windows of the houses respectivelly. Go to _src/dns.c_ and you will be able to edit some things of the system bellow.

## **Lit up windows**

Definig `LIT_UP_TIME` you can change the hours that the colors will be iluminated, also `sLightingColours` Controls all colors that will be iluminated at night and for what color it do. Each entry of the table uses the struct `struct lightingColour`.

> `u8 paletteNum;` The number of the palette to be iluminated (0-15)                                                                                                                    
> `u8 colourNum;` The color slot of the palette that will be ilumitaded (0-15)                                                                                                   
> `u16 lightColour;` The color that is used when iluminated (RGB)                                                                                                                                                                                                                                

You can use the variable `gRtcLocation` to check all of the struct fields, alternatively you can use the function `GetDNSTimeLapseIsNight` to check directly if it's currently day or night, it returns `TRUE` if it's night or `FALSE` if not.

# **Rtc based events**

I edited the Rtc code to allows it to execute some functions you want based on various periods changes, specifically based on per month, per day, per hour and per minutes. To add any function based on it go to _src/rtc_events.c_ and just add a call to you function in `DoPerMonthBasedEvents`, `DoPerDayBasedEvents`, `DoPerHourBasedEvents` or `DoPerMinuteBasedEvents` respectivelly.