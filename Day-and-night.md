The Day/Night (Dns) system was one of the earliest features introduced by GF in Gen2 games and all subsequent games of the saga, except for the Gen3 games that don't use this system even though Pokémon Emerald has a native Real Time Clock (Rtc), but for Pokémon FireRed it's worse since they don't have a native Rtc to be similar to the Gen1 games. The Dns of this repo is a port of [**Samu/Xhyzi**](https://github.com/Xhyzi/pokeemerald/tree/day-and-night)'s Dns for the Pokémon Emerald decomps, using the [Rtc](https://github.com/bugdorderoms/pokefirered/wiki/Real-time-clock) of this repo.

# **Configuration**

The system was designed to be configurable and adaptable to its various needs. In the _inserts.h_ file, you can change `USE_DNS_IN_BATTLE` and `LIT_UP_WINDOWS` to `TRUE` or `FALSE` to determine whether the system affects the battle and whether it lights up the windows of the houses, respectively. Go to _src/dns.c_ to make further edits to the system.

## **Light up windows**

By defining `LIT_UP_TIME`, you can change the hours during which the colors will be illuminated if `LIT_UP_WINDOWS` is defined as `TRUE`. Additionally, `sLightingColours` controls all the colors that will be illuminated at night and specifies the respective color. Each entry in the table utilizes the `lightingColour` structure.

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