To help the quickly edition of various modifications made to the game i added a file in _include/constants/_ called _inserts.h_ with various things that can be edited while a simple line change, just define it to `TRUE` or `FALSE` to keep the changes on compiling or not, see below a complete list of the things and a description of how edit it in order of the file.

# **Exp. Block based on badge count**
It blocks the gain of Exp in battle based on the number of badges you has obtained. Ex: Before defeat brock you can only level up to the max level of **16**, up to Brock but before Mist your max level is **20**. 
* **How i change the max level of each badge?**:
In the file _src/battle_script_commands.h_ you will see for a table called `sExpBlockLevels` like that:
>     16, //badge 1
>     20, //badge 2
>     25, //badge 3
>     30, //badge 4
>     35, //badge 5
>     40, //badge 6
>     45, //badge 7
>     50, //badge 8
Each number on this table is the max level of each gym, **16** to Brock, **20** to Mist, **25** to Lt. Surge, etc. You just need to edit the numbers above on what level you want to be the level cap for each gym.

# **Overworld poison survival**
While in the overworld Pokemons that are with the status condition poison don't die for it and survives with **1** HP.

# **Sleep, Paralyse, Burn and Confusion update**
It updates the effects of these status conditions to the latest gens. Sleep counter will change from **2-5** to **1-3** turns, paralyse speed drop will change from **75%** to **50%**, Burn attack drop will change from **1/8** to **1/16** and confusion self-damage chance will change from **50%** to **33%**.