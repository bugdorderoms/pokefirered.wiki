The Dns(Day and night) system was one of the most ancient feature of GF, introduced in the Gen2 games and all subsequent games of the saga. except for the Gen3 games that don't use this system even Pokémon emerald having a native Rtc(Real time clock), but for Pokémon fire red it's worse since they don't have a native Rtc because to be similar to the Gen1 of games. The Dns of this repo is a port of [**Samu/Xhyzi**'s Dns](https://github.com/Xhyzi/pokeemerald/tree/day-and-night) for the Pokémon emerald decomps, using the [Rtc](https://github.com/bugdorderoms/pokefirered/wiki/Real-time-clock) of this repo.

# **Configuration**

the system was written to be configurable and adaptable to its various needs. In _include/dns.h_ you can change `USE_DNS_IN_BATTLE` and `LIT_UP_WINDOWS` to `TRUE` or `FALSE` so the system can affects or not the battle, and can or not lit up the windows of the houses respectivelly. Go to _src/dns.c_ and you will be able to edit some things of the system bellow.

## **Lit up windows**

Definig `LIT_UP_TIME` you can change the hours that the colors will be iluminated if `LIT_UP_WINDOWS` was defined as `TRUE`, also `sLightingColours` controls all colors that will be iluminated at night and for what color it do. Each entry of the table uses the struct `struct lightingColour`.

> `u8 paletteNum;` The number of the palette to be iluminated (0-15)                                                                                                                    
> `u8 colourNum;` The color slot of the palette that will be ilumitaded (0-15)                                                                                                   
> `u16 lightColour;` The color that is used when iluminated (RGB)                                                                                                                                                                                                                                

So the first entry of the table will illuminate the color 1 of the palette 0 with the RGB color (30, 30, 5).

> `.paletteNum = 0,`                                                                                                                                                                 
> `.colourNum = 1,`                                                                                                                                         
> `.lightColour = RGB2(30, 30, 5),`                                                                                                                         

## **Color filtering**

The color filtering substracts proportionaly from the original color a filter color to create an smooth transition effect, the filtering colors for each time period can be edited to match your needs. This filters are applied the same way in overworld and battle(if `USE_DNS_IN_BATTLE` is defined).

`sMidnightFilters`, `sDawnFilters`, `sDayFilter`, `sSunsetFilters`, `sNightfallFilters` and `sNightFilter` are filter colors table of each time periods.

## **Dns exceptions**

### **Unaffected maps**

`sDNSMapExceptions` has defined all maps that are not affected by the Dns, like indoors. Change this if you want.

### **Unaffected palettes**

The palettes that are affected or not by the system is divided in two parts, while in the Overworld(`sOWPalExceptions`) and in Battle(`sCombatPalExceptions`), palettes of the Background(0-15) and of the Sprites(16-31). Defining it as `DNS_PAL_EXCEPTION` it will be not affected and defining as `DNS_PAL_ACTIVE` it will be, it's used to fix Ui's like text boxes.

### **Unaffected sprites**

Some sprite palettes are handled to be not affected by the system based on it's tag, because the dynamic palettes system the sprite palettes can be loaded in different slots each time, so you can fix it to be not affect adding it's tag to `sPaletteTagExceptions`. This table is valid for battle and overworld, but because battle sprites are not affected at all you don't need to fix anything(but it's still here in case of changes in it).

# **Encounters**