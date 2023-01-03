The midifications has been added a file in _include/constants/_ called _inserts.h_ with various things that can be edited while a simple line change just define it to `TRUE` or `FALSE` to keep the changes on compiling or not, see below a complete list of the things and a description of how change it in order of the file.

# **Exp. Block based on badge count**
It blocks the gain of Exp in battle based on the number of badges you has obtained. Ex: Before defeat brock you can only level up to the max level of **16**, up to Brock but before Mist your max level is **20**. 
* **How i change the max level of each badge?**:
In the file _src/battle_script_commands.h_ you will see for a table called `sExpBlockLevels` like that:

>                                                      static const u8 sExpBlockLevels[] =
{
    16, //badge 1
    20, //badge 2
    25, //badge 3
    30, //badge 4
    35, //badge 5
    40, //badge 6
    45, //badge 7
    50, //badge 8
};

Each number on this table is the max level of each gym **16** to Brock, **20** to Mist, **25** to Lt. Surge, etc.