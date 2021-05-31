MidnightConfig is a config library that aims to stay compact and single-file, so it can be easily included into mods.
To use MidnightConfig in your mods you can either include MidnightLib or just the single class that can be found [here](https://github.com/TeamMidnightDust/MidnightLib/blob/main/src/main/java/eu/midnightdust/lib/config/MidnightConfig.java).

To get started, you must create a public class that extends MidnightConfig. In this class your variables can be stored and accessed.  
Here you can see the contents of an example config class (also available as a java class [here](https://github.com/TeamMidnightDust/MidnightLib/blob/main/src/main/java/eu/midnightdust/lib/config/MidnightConfigExample.java))

    @Comment public static Comment text1;                       // Comments are used display text in the config screen.
    @Entry public static int fabric = 16777215;                 // Example for an int option
    @Entry public static double world = 1.4D;                   // Example for a double option
    @Entry public static boolean showInfo = true;               // Example for a boolean option
    @Entry public static String name = "Hi";                    // Example for a string option
    @Entry public static TestEnum testEnum = TestEnum.FABRIC;   // Example for an enum option
    public static enum TestEnum {                               // Enums allow the user to cycle through predefined options
        QUILT, FABRIC
    }
    @Entry(min=10,max=30) public static int hello = 15675965;   // - The entered number has to be larger than 10 and smaller than 30


    public static int imposter = 16777215;                      // - Entries without an @Entry or @Comment annotation are ignored

The .json language file for your config class could look similar to this:


    
    {
	    "modid.midnightconfig.title":"I am a title",        // "*.midnightconfig.title" defines the title of the screen
	    "modid.midnightconfig.text1":"I am a comment *u*",  // Translation for the comment "text1" defined in the example config
	    "modid.midnightconfig.name":"Pet Name",             // Translation for the field "name" defined in the example config
	    "modid.midnightconfig.name.tooltip":"Name your Pet! \n I am a new line uwu",
	    // When hovering over the option "showInfo",
	    // this text will appear as a tooltip.
	    // "\n" inserts a line break.
	    "modid.midnightconfig.fabric":"I am an int",
	    "modid.midnightconfig.world":"I am a double",
	    "modid.midnightconfig.showInfo":"I am a boolean",
	    "modid.midnightconfig.hello":"I am a limited int!",
	    "modid.midnightconfig.testEnum":"I am an enum!",
	    "modid.midnightconfig.enum.TestEnum.FABRIC":"Fancy",
	    "modid.midnightconfig.enum.TestEnum.QUILT":"Fabulous"
    }
    

    
To initialize the config you have to call `MidnightConfig.init("modid", MidnightConfigExample.class);` in your ModInitializer.  
To get an instance of the config screen you have to call `MidnightConfig.getScreen(parent, "modid");`  
The code in your ModMenu integration class would look something like this:  
    ` 
@Override

    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return parent -> MidnightConfig.getScreen(parent, "modid");
    }`