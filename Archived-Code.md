# Archived Code Table of Contents

1. [geolocation(v1).java](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#geolocationv1java)
2. [commands.java](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#commandsjava)
3. [JarniteBattleGrounds.java](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#jarnitebattlegroundsjava)
4. [inventory.java](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#inventoryjava)
5. [Progress Bars](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#progress-bars) (load_mv_sneak.java, load_mv_walk.java, load_mv_sprint.java, load_mv_drive.java)
6. [geolocation(v2).java](https://github.com/tech4kstudios/Jarnite/wiki/Archived-Code#geolocationv2java)

## geolocation(v1).java
````
import java.util.*;

public class geolocation {

  //Variable for calling methods of the commands class
  static commands cmds = new commands();

  //Sets the starting spawn location
  static String location = "north_jen_city";

  //Creates a new scanner called input
  static Scanner input = new Scanner(System.in);
  static String cmd;

  public static void main(String[] args) {

    LocationLibrary();

  }

  static void LocationLibrary() {
    //Location Library
    while(true) {

    if(location == "kiren_hills"){
      kiren_hills();
    }
    else if(location == "hersha_forest"){
      hersha_forest();
    } /*
    else if(location == "mana_lake"){
      mana_lake();
    }
    else if(location == "serga_lake"){
      serga_lake();
    }
    else if(location == "trenlo_hills"){
      trenlo_hills();
    }
    else if(location == "surrey_hills"){
      surrey_hills();
    }
    else if(location == "nimba_hills"){
      nimba_hills();
    }
    else if(location == "serpa_forest"){
      serpa_forest();
    }
    else if(location == "harvey_village"){
      harvey_village();
    }
    else if(location == "nambi_hills"){
      nambi_hills();
    }
    else if(location == "shorte_plane"){
      shorte_plane();
    }
    else if(location == "longdon_plane"){
      longdon_plane();
    }
    else if(location == "north_jen_city"){
      north_jen_city();
    }
    else if(location == "chiffley_village"){
      chiffley_village();
    }
    else if(location == "kelna_forest"){
      kelna_forest();
    }
    else if(location == "brupton_plane"){
      brupton_plane();
    }
    else if(location == "west_jen_city"){
      west_jen_city();
    }
    else if(location == "jen_city_centre"){
      jen_city_centre();
    }
    else if(location == "east_jen_city"){
      east_jen_city();
    }
    else if(location == "frena_district"){
      frena_district();
    }
    else if(location == "pahje_district"){
      pahje_district();
    }
    else if(location == "mika_district"){
      mika_district();
    }
    else if(location == "south_jen_city"){
      south_jen_city();
    }
    else if(location == "lucto_district"){
      lucto_district();
    }
    else if(location == "yana_district"){
      yana_district();
    } */
    }
  }

  static void kiren_hills() {
    System.out.println("geolocation.current = " + location);
    System.out.println("geolocation.east = hersha_forest [2, 1]");
    System.out.println("geolocation.south = surrey_hills [1, 2]");
    System.out.println("geolocation.next = ");
    cmd = input.next();

    if(cmd == "?"){
      //ListOfCommands();

      System.out.println("---------[ LIST OF COMMANDS ]---------");
      System.out.println("/inv                    Opens inventory");
      System.out.println("/[entity] stat          Shows stats about an entity");
      System.out.println("/mv [x] [y]             Moves player to specified coordinates");
      System.out.println("/[item] pickup          Picks up an item");
      System.out.println("/[item] drop            Drops an item");
      System.out.println("/heal                   Heals the player using first aid kits");
      System.out.println("/[item] equip           Equips the item");
      System.out.println("-------[ END LIST OF COMMANDS ]-------");

    }
    else if(cmd == "/mv 2 1") {
      location = "hersha_forest"; //East
    }
    else if(cmd == "/mv 1 2") {
      location = "surrey_hills"; //South
    }
    else {
      cmds.AskForHelp();
      //System.out.println("Unknown command, type '?' for a list of commands!");
    }

  }

  static void hersha_forest() {
    System.out.println("geolocation.current = " + location);
    System.out.println("geolocation.east = mana_lake [3, 1]");
    System.out.println("geolocation.south = nimba_hills [2, 2]");
    System.out.println("geolocation.west = kiren_hills [1, 1]");
    System.out.println("geolocation.next = ");
    cmd = input.next();

    if(cmd == "?"){
      //ListOfCommands(); //Help Page

      System.out.println("----------[ LIST OF COMMANDS ]----------");
      System.out.println("/inv                      Opens inventory");
      System.out.println("/[entity] stat            Shows stats about an entity");
      System.out.println("/mv [x] [y]               Moves player to specified coordinates");
      System.out.println("/[item] pickup            Picks up an item");
      System.out.println("/[item] drop              Drops an item");
      System.out.println("/heal                     Heals the player using first aid kits");
      System.out.println("/[item] equip             Equips the item");
      System.out.println("--------[ END LIST OF COMMANDS ]--------");

    }
    else if(cmd == "/mv 3 1") {
      location = "mana_lake"; //East
    }
    else if(cmd == "/mv 2 2") {
      location = "nimba_hills"; //South
    }
    else if(cmd == "/mv 1 1") {
      location = "kiren_hills"; //West
    }
    else {
      cmds.AskForHelp();
    }

      input.close();

  }

}
````

## commands.java
````
import java.util.*;
//import geolocation.*;

public class commands {

  //Variable for calling methods of the geolocation class
  static geolocation gps = new geolocation();

  public static void main(String[] args) {


    System.out.println("Enter command"); //Used for testing purposes

  }

    static void AskForHelp() {
      //Create new scanner called helper_input
      Scanner helper_input = new Scanner(System.in);

      //Notify user of incorrect command and check for user input
      System.out.println("Unknown command, type '?' for a list of commands!");
      String helper_cmd = helper_input.next();

      //Process user input and provide respose
      if (helper_cmd.equals("?")) {
         ListOfCommands();
       }
      else {
        gps.LocationLibrary();
      }

    }

    static void ListOfCommands() {
      //List of Commands Output
      System.out.println("---------[ LIST OF COMMANDS ]---------");
      System.out.println("/inv                    Opens inventory");
      System.out.println("/[entity] stat          Shows stats about an entity");
      System.out.println("/mv [x] [y]             Moves player to specified coordinates");
      System.out.println("/[item] pickup          Picks up an item");
      System.out.println("/[item] drop            Drops an item");
      System.out.println("/heal                   Heals the player using first aid kits");
      System.out.println("/[item] equip           Equips the item");
      System.out.println("-------[ END LIST OF COMMANDS ]-------");
    }

}
````

## JarniteBattleGrounds.java
````
import java.util.*;

public class JarniteBattleGrounds {

  //Sets the starting spawn location
  static String location = "kiren_hills"; //TODO: Need to convert to randomized version later on

  //Creates a new scanner called input - USED IN GEOLOCATION
  static Scanner input = new Scanner(System.in);
  static String cmd;

  //Declaring inventory system entities
  static int car_keys;

  public static void main(String[] args) {
    //Launches main menu when program is run
    MainMenu();

  }

// ----------[ 1- MAIN MENU ]----------

  static void MainMenu() {
    //Creates a new scanner called MenuInput
    Scanner menu_input = new Scanner(System.in);

    //Prints out main menu pseudo-gui
    System.out.println("*************************************************************************");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*               ~ WELCOME TO THE JARNITE BATTLE GROUNDS ~               *");
    System.out.println("*                                                                       *");
    System.out.println("*                 Select an option to begin:                            *");
    System.out.println("*                   1. Start                                            *");
    System.out.println("*                   2. Quit                                             *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*                                                                       *");
    System.out.println("*  Version: JBG-1.0-alpha                                               *");
    System.out.println("*  © 2018 | Tech4K Studios                                              *");
    System.out.println("*************************************************************************");

    //Requests input from user
    String menu_selection = menu_input.next();

    //Processes the request
    if (menu_selection.equals("1")) {
      //Send user to starting location
      LocationLibrary();
    }
    else if (menu_selection.equals("2")) {
      //Terminate the program
      System.exit(0);
    }
    else {
      System.out.println("Unknown option, try again!");
      MainMenu();
    }

    //Close menu_input scanner
    menu_input.close();
  }

// ----------[ 2- COMMANDS ]----------

  static void AskForHelp() {
    //Create new scanner called helper_input
    Scanner helper_input = new Scanner(System.in);

    //Notify user of incorrect command and check for user input
    System.out.println("Unknown command, type '?' for a list of commands!");
    String helper_cmd = helper_input.next();

    //Process user input and provide respose
    if (helper_cmd.equals("?")) {
      ListOfCommands();
    }
    else {
      LocationLibrary();
    }

    //Close menu_input scanner
    helper_input.close();
  }

  static void ListOfCommands() {
    //List of Commands Output
    System.out.println(" ");
    System.out.println("--------------------------[ LIST OF COMMANDS ]--------------------------");
    System.out.println("inv                    Opens inventory");
    System.out.println("[entity] stat          Shows stats about an entity");
    System.out.println("mv [x] [y]             Moves player to specified coordinates");
    System.out.println("[item] pickup          Picks up an item");
    System.out.println("[item] drop            Drops an item");
    System.out.println("heal                   Heals the player using first aid kits");
    System.out.println("[item] equip           Equips the item");
    System.out.println("------------------------[ END LIST OF COMMANDS ]------------------------");
    System.out.println(" ");
  }

// ----------[ 3- GEOLOCATION ]----------

  static void LocationLibrary() {

    while(true) {

    if(location.equals("kiren_hills")){
      kiren_hills();
    }
    else if(location.equals("hersha_forest")){
      hersha_forest();
    }
    else if(location == "mana_lake"){
      mana_lake();
    } /*
    else if(location == "serga_lake"){
      serga_lake();
    }
    else if(location == "trenlo_hills"){
      trenlo_hills();
    }
    else if(location == "surrey_hills"){
      surrey_hills();
    }
    else if(location == "nimba_hills"){
      nimba_hills();
    }
    else if(location == "serpa_forest"){
      serpa_forest();
    }
    else if(location == "harvey_village"){
      harvey_village();
    }
    else if(location == "nambi_hills"){
      nambi_hills();
    }
    else if(location == "shorte_plane"){
      shorte_plane();
    }
    else if(location == "longdon_plane"){
      longdon_plane();
    }
    else if(location == "north_jen_city"){
      north_jen_city();
    }
    else if(location == "chiffley_village"){
      chiffley_village();
    }
    else if(location == "kelna_forest"){
      kelna_forest();
    }
    else if(location == "brupton_plane"){
      brupton_plane();
    }
    else if(location == "west_jen_city"){
      west_jen_city();
    }
    else if(location == "jen_city_centre"){
      jen_city_centre();
    }
    else if(location == "east_jen_city"){
      east_jen_city();
    }
    else if(location == "frena_district"){
      frena_district();
    }
    else if(location == "pahje_district"){
      pahje_district();
    }
    else if(location == "mika_district"){
      mika_district();
    }
    else if(location == "south_jen_city"){
      south_jen_city();
    }
    else if(location == "lucto_district"){
      lucto_district();
    }
    else if(location == "yana_district"){
      yana_district();
    } */
    else{
      System.out.println("ADMIN: Location not found!"); //ADMIN: System message, not for user
    }

    }
  }

// ----------[ 3.1- Global Positioning ]----------

  static void kiren_hills() {
    System.out.println(" ");
    System.out.println("geolocation.current = " + location);
    System.out.println("geolocation.east = hersha_forest");
    System.out.println("geolocation.south = surrey_hills");
    System.out.println("geolocation.next = ");
    cmd = input.next();

    if(cmd.equals("mv-sneak.east")) {
      load_mv_sneak();
      location = "hersha_forest"; //East
    }
    else if(cmd.equals("mv-walk.east")) {
      load_mv_walk();
      location = "hersha_forest"; //East
    }
    else if(cmd.equals("mv-sprint.east")) {
      load_mv_sprint();
      location = "hersha_forest"; //East
    }
    else if(cmd.equals("mv-drive.east") && car_keys == 1) {
      load_mv_drive();
      location = "hersha_forest"; //East
    }
    else if(cmd.equals("mv-drive.east") && car_keys == 0) {
      System.out.println("Scour the map to find the car keys to be able to drive.");
      kiren_hills();
    }
    else if(cmd.equals("mv-sneak.south")) {
      location = "surrey_hills"; //South
    }
    else if(cmd.equals("mv-walk.south")) {
      load_mv_walk();
      location = "surrey_hills"; //South
    }
    else if(cmd.equals("mv-sprint.south")) {
      load_mv_sprint();
      location = "surrey_hills"; //South
    }
    else if(cmd.equals("mv-drive.south") && car_keys == 1) {
      load_mv_drive();
      location = "surrey_hills"; //South
    }
    else if(cmd.equals("mv-drive.south") && car_keys == 0) {
      System.out.println("Scour the map to find the car keys to be able to drive.");
      kiren_hills();
    }
    else {
      AskForHelp();
      //System.out.println("Unknown command, type '?' for a list of commands!");
    }

  }

  static void hersha_forest() {
    System.out.println(" ");
    System.out.println("geolocation.current = " + location);
    System.out.println("geolocation.east = mana_lake");
    System.out.println("geolocation.south = nimba_hills");
    System.out.println("geolocation.west = kiren_hills");
    System.out.println("geolocation.next = ");
    cmd = input.next();

    if(cmd.equals("mv-sneak.east")) {
      load_mv_sneak();
      location = "mana_lake"; //East
    }
    else if(cmd.equals("mv-walk.east")) {
      load_mv_walk();
      location = "mana_lake"; //East
    }
    else if(cmd.equals("mv-sprint.east")) {
      load_mv_sprint();
      location = "mana_lake"; //East
    }
    else if(cmd.equals("mv-drive.east") && car_keys == 1) {
      load_mv_drive();
      location = "mana_lake"; //East
    }
    else if(cmd.equals("mv-drive.east") && car_keys == 0) {
      System.out.println("Scour the map to find the car keys to be able to drive.");
      hersha_forest();
    }
    if(cmd.equals("mv-sneak.south")) {
      load_mv_sneak();
      location = "nimba_hills"; //South
    }
    else if(cmd.equals("mv-walk.south")) {
      load_mv_walk();
      location = "nimba_hills"; //South
    }
    else if(cmd.equals("mv-sprint.south")) {
      load_mv_sprint();
      location = "nimba_hills"; //South
    }
    else if(cmd.equals("mv-drive.south") && car_keys == 1) {
      load_mv_drive();
      location = "nimba_hills"; //South
    }
    else if(cmd.equals("mv-drive.south") && car_keys == 0) {
      System.out.println("Scour the map to find the car keys to be able to drive.");
      hersha_forest();
    }
    if(cmd.equals("mv-sneak.west")) {
      load_mv_sneak();
      location = "kiren_hills"; //West
    }
    else if(cmd.equals("mv-walk.west")) {
      load_mv_walk();
      location = "kiren_hills"; //West
    }
    else if(cmd.equals("mv-sprint.west")) {
      load_mv_sprint();
      location = "kiren_hills"; //West
    }
    else if(cmd.equals("mv-drive.west") && car_keys == 1) {
      load_mv_drive();
      location = "kiren_hills"; //West
    }
    else if(cmd.equals("mv-drive.west") && car_keys == 0) {
      System.out.println("Scour the map to find the car keys to be able to drive.");
      hersha_forest();
    }
    else {
      AskForHelp();
      //System.out.println("Unknown command, type '?' for a list of commands!");
    }

  }

  static void mana_lake() {
    System.out.println(" ");
    System.out.println("geolocation.current = " + location);
    System.out.println("geolocation.east = serga_lake");
    System.out.println("geolocation.south = harvey_village");
    System.out.println("geolocation.west = mana_lake");
    System.out.println("geolocation.next = ");
    cmd = input.next();

    if(cmd.equals("mv.east")) {
      location = "serga_lake"; //East
    }
    else if(cmd.equals("mv.south")) {
      location = "harvey_village"; //South
    }
    else if(cmd.equals("mv.west")) {
      location = "mana_lake"; //West
    }
    else {
      AskForHelp();
    }

  }

// ----------[ 3.2- Progress Bars ]----------

  static void load_mv_sneak() {
    //Convert chars to array
    String message = "[----------------------------------------]";
    char[] chars = message.toCharArray();

    //Print a char from the array, then sleep for specified time
    for (int i = 0; i < chars.length; i++) {
        System.out.print(chars[i]);
        Thread.sleep(250); //10s
    }
  }

  static void load_mv_walk() {
    //Convert chars to array
    String message = "[----------------------------------------]";
    char[] chars = message.toCharArray();

    //Print a char from the array, then sleep for specified time
    for (int i = 0; i < chars.length; i++) {
        System.out.print(chars[i]);
        Thread.sleep(175); //7s
    }
  }

  static void load_mv_sprint() {
    //Convert chars to array
    String message = "[----------------------------------------]";
    char[] chars = message.toCharArray();

    //Print a char from the array, then sleep for specified time
    for (int i = 0; i < chars.length; i++) {
        System.out.print(chars[i]);
        Thread.sleep(125); //5s
    }
  }

  static void load_mv_drive() {
    //Convert chars to array
    String message = "[----------------------------------------]";
    char[] chars = message.toCharArray();

    //Print a char from the array, then sleep for specified time
    for (int i = 0; i < chars.length; i++) {
        System.out.print(chars[i]);
        Thread.sleep(50); //2s
    }
  }

// ----------[ 4- INVENTORY SYSTEM ]----------

  public static void InventorySystem() {

    //DEFINING PROPERTIES //TODO: Temporary file, set up proper pickup system
    car_keys = 1;
  }

// ----------[ 4.2- Inventory Checks ]----------

  static void inv_check_car_keys() {
    if(car_keys == 1) {
      load_mv_drive();
    }
    else {
      System.out.println("Scour the map to find the car keys to be able to drive.");
    }
  }

  //input.close();

}
````

## SlowPrintText.java
````
public class SlowPrintText {

    public static void main(String[] args) throws InterruptedException {
        // Get message, convert to char array
        String message = "[----------------------------------------]";
        char[] chars = message.toCharArray();

        // Print a char from the array, then sleep for 1/10 second
        for (int i = 0; i < chars.length; i++) {
            System.out.print(chars[i]);
            Thread.sleep(125);
        }
        // Repeat for all chars
    }

}

/*

500 = 20 Seconds = N/A

250 = 10 Seconds = Sneak
175 = 7 Seconds = Walk
125 = 5 Seconds = Run/Sprint
50 = 2 Second = Drive

*/
````

## Progress Bars
### load_mv_sneak.java
````
//Define package
package jarnite;

public class load_mv_sneak {

    public static void main(String[] args) throws InterruptedException {
      //Convert chars to array
      String message = "[----------------------------------------]";
      char[] chars = message.toCharArray();

      //Print a char from the array, then sleep for specified time
      for (int i = 0; i < chars.length; i++) {
          System.out.print(chars[i]);
          Thread.sleep(250); //10s
      }
    }

}

/*

500 = 20 Seconds = N/A

250 = 10 Seconds = Sneak
175 = 7 Seconds = Walk
125 = 5 Seconds = Run/Sprint
50 = 2 Second = Drive

*/
````
### load_mv_walk.java
````
//Define package
package jarnite;

public class load_mv_walk {

    public static void main(String[] args) throws InterruptedException {
      //Convert chars to array
      String message = "[----------------------------------------]";
      char[] chars = message.toCharArray();

      //Print a char from the array, then sleep for specified time
      for (int i = 0; i < chars.length; i++) {
          System.out.print(chars[i]);
          Thread.sleep(175); //7s
      }
    }

}

/*

500 = 20 Seconds = N/A

250 = 10 Seconds = Sneak
175 = 7 Seconds = Walk
125 = 5 Seconds = Run/Sprint
50 = 2 Second = Drive

*/
````
### load_mv_sprint.java
````
//Define package
package jarnite;

public class load_mv_sprint {

    public static void main(String[] args) throws InterruptedException {
      //Convert chars to array
      String message = "[----------------------------------------]";
      char[] chars = message.toCharArray();

      //Print a char from the array, then sleep for specified time
      for (int i = 0; i < chars.length; i++) {
          System.out.print(chars[i]);
          Thread.sleep(125); //5s
      }
    }

}

/*

500 = 20 Seconds = N/A

250 = 10 Seconds = Sneak
175 = 7 Seconds = Walk
125 = 5 Seconds = Run/Sprint
50 = 2 Second = Drive

*/
````
### load_mv_drive.java
````
//Define package
package jarnite;

public class load_mv_drive {

    public static void main(String[] args) throws InterruptedException {
      //Convert chars to array
      String message = "[----------------------------------------]";
      char[] chars = message.toCharArray();

      //Print a char from the array, then sleep for specified time
      for (int i = 0; i < chars.length; i++) {
          System.out.print(chars[i]);
          Thread.sleep(50); //2s
      }
    }

}

/*

500 = 20 Seconds = N/A

250 = 10 Seconds = Sneak
175 = 7 Seconds = Walk
125 = 5 Seconds = Run/Sprint
50 = 2 Second = Drive

*/
````

## geolocation(v2).java
````
//Define package
package jarnite;

//Import dependencies
import java.util.Scanner;
import java.util.Random;

public class geolocation {

  //Sets the static starting spawn location
  //static String location = "kiren_hills";

  //Generate random starting spawn location
  static String [] locations = {"kiren_hills","hersha_forest","mana_lake","serga_lake","trenlo_hills","surrey_hills","nimba_hills","serpa_forest", "harvey_village", "nambi_hills", "shorte_plane", "longdon_plane", "north_jen_city", "chiffley_village", "kelna_forest", "brupton_plane", "west_jen_city", "jen_city_centre", "east_jen_city", "frena_district", "pahje_district", "mika_district", "south_jen_city", "lucto_district", "yana_district"}; //Index 0 to 24
  static Random RandomLocation = new Random();
  static int LocationNumber = RandomLocation.nextInt(25);
  static String location = locations[LocationNumber];

  //Creates a new scanner called input - USED IN GEOLOCATION
  static Scanner input = new Scanner(System.in);
  static String cmd;

  //Define Car Keys
  static int car_keys = inventory.car_keys;

// ----------[ GEOLOCATION ]----------

  public static void main(String[] args) throws InterruptedException {
    LocationLibrary(args);
  }

  static void LocationLibrary(String[] args) throws InterruptedException {

    while(true) {

    if(location.equals("kiren_hills")){
      kiren_hills(args);
    }
    else if(location.equals("hersha_forest")){
      hersha_forest(args);
    }
    else if(location == "mana_lake"){
      mana_lake(args);
    }
    else if(location == "serga_lake"){
      serga_lake(args);
    }
    else if(location == "trenlo_hills"){
      trenlo_hills(args);
    }
    else if(location == "surrey_hills"){
      surrey_hills(args);
    }
    else if(location == "nimba_hills"){
      nimba_hills(args);
    }
    else if(location == "serpa_forest"){
      serpa_forest(args);
    }
    else if(location == "harvey_village"){
      harvey_village(args);
    }
    else if(location == "nambi_hills"){
      nambi_hills(args);
    }
    else if(location == "shorte_plane"){
      shorte_plane(args);
    }
    else if(location == "longdon_plane"){
      longdon_plane(args);
    }
    else if(location == "north_jen_city"){
      north_jen_city(args);
    }
    else if(location == "chiffley_village"){
      chiffley_village(args);
    }
    else if(location == "kelna_forest"){
      kelna_forest(args);
    }
    else if(location == "brupton_plane"){
      brupton_plane(args);
    }
    else if(location == "west_jen_city"){
      west_jen_city(args);
    }
    else if(location == "jen_city_centre"){
      jen_city_centre(args);
    }
    else if(location == "east_jen_city"){
      east_jen_city(args);
    }
    else if(location == "frena_district"){
      frena_district(args);
    }
    else if(location == "pahje_district"){
      pahje_district(args);
    }
    else if(location == "mika_district"){
      mika_district(args);
    }
    else if(location == "south_jen_city"){
      south_jen_city(args);
    }
    else if(location == "lucto_district"){
      lucto_district(args);
    }
    else if(location == "yana_district"){
      yana_district(args);
    }
    else{
      System.out.println("ADMIN: Location not found!"); //ADMIN: System message, not for user
    }

    }
  }

// ----------[ Global Positioning ]----------

static void kiren_hills(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.east = hersha_forest");
  System.out.println("geolocation.south = surrey_hills");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(args);
    location = "hersha_forest"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "hersha_forest"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "hersha_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "hersha_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    kiren_hills(args);
  }
  else if(cmd.equals("mv-sneak.south")) {
    location = "surrey_hills"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "surrey_hills"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "surrey_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "surrey_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    kiren_hills(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void hersha_forest(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.east = mana_lake");
  System.out.println("geolocation.south = nimba_hills");
  System.out.println("geolocation.west = kiren_hills");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mana_lake"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mana_lake"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mana_lake"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mana_lake"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    hersha_forest(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nimba_hills"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nimba_hills"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nimba_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nimba_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    hersha_forest(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "kiren_hills"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "kiren_hills"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "kiren_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "kiren_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    hersha_forest(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void mana_lake(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.east = serga_lake");
  System.out.println("geolocation.south = serpa_forest");
  System.out.println("geolocation.west = hersha_forest");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serga_lake"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serga_lake"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serga_lake"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serga_lake"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mana_lake(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serpa_forest"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serpa_forest"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serpa_forest"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serpa_forest"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mana_lake(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "hersha_forest"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "hersha_forest"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "hersha_forest"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "hersha_forest"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mana_lake(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void serga_lake(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.east = trenlo_hills");
  System.out.println("geolocation.south = harvey_village");
  System.out.println("geolocation.west = mana_lake");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "trenlo_hills"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "trenlo_hills"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "trenlo_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "trenlo_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serga_lake(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "harvey_village"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "harvey_village"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "harvey_village"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "harvey_village"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serga_lake(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mana_lake"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mana_lake"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mana_lake"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mana_lake"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serga_lake(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void trenlo_hills(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.south = nambi_hills");
  System.out.println("geolocation.west = serga_lake");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nambi_hills"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nambi_hills"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nambi_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nambi_hills"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    trenlo_hills(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serga_lake"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serga_lake"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serga_lake"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serga_lake"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    trenlo_hills(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void surrey_hills(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = kiren_hills");
  System.out.println("geolocation.east = nimba_hills");
  System.out.println("geolocation.south = shorte_plane");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "kiren_hills"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "kiren_hills"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "kiren_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "kiren_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    surrey_hills(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nimba_hills"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nimba_hills"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nimba_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nimba_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    surrey_hills(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "shorte_plane"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "shorte_plane"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "shorte_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "shorte_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    surrey_hills(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void nimba_hills(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = hersha_forest");
  System.out.println("geolocation.east = serpa_forest");
  System.out.println("geolocation.south = longdon_plane");
  System.out.println("geolocation.west = surrey_hills");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "hersha_forest"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "hersha_forest"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "hersha_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "hersha_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nimba_hills(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serpa_forest"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serpa_forest"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serpa_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serpa_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nimba_hills(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "longdon_plane"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "longdon_plane"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "longdon_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "longdon_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nimba_hills(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "surrey_hills"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "surrey_hills"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "surrey_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "surrey_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nimba_hills(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void serpa_forest(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = mana_lake");
  System.out.println("geolocation.east = harvey_village");
  System.out.println("geolocation.south = north_jen_city");
  System.out.println("geolocation.west = nimba_hills");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mana_lake"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mana_lake"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mana_lake"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mana_lake"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serpa_forest(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "harvey_village"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "harvey_village"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "harvey_village"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "harvey_village"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serpa_forest(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "north_jen_city"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "north_jen_city"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "north_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "north_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serpa_forest(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nimba_hills"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nimba_hills"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nimba_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nimba_hills"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    serpa_forest(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void harvey_village(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = serga_lake");
  System.out.println("geolocation.east = nambi_hills");
  System.out.println("geolocation.south = chiffley_village");
  System.out.println("geolocation.west = serpa_forest");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serga_lake"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serga_lake"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serga_lake"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serga_lake"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    harvey_village(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nambi_hills"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nambi_hills"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nambi_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nambi_hills"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    harvey_village(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "chiffley_village"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "chiffley_village"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "chiffley_village"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "chiffley_village"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    harvey_village(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serpa_forest"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serpa_forest"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serpa_forest"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serpa_forest"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    harvey_village(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void nambi_hills(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = trenlo_hills");
  System.out.println("geolocation.south = kelna_forest");
  System.out.println("geolocation.west = harvey_village");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "trenlo_hills"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "trenlo_hills"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "trenlo_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "trenlo_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nambi_hills(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "kelna_forest"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "kelna_forest"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "kelna_forest"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "kelna_forest"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nambi_hills(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "harvey_village"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "harvey_village"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "harvey_village"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "harvey_village"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    nambi_hills(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void shorte_plane(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = surrey_hills");
  System.out.println("geolocation.east = longdon_plane");
  System.out.println("geolocation.south = brupton_plane");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "surrey_hills"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "surrey_hills"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "surrey_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "surrey_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    shorte_plane(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "longdon_plane"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "longdon_plane"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "longdon_plane"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "longdon_plane"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    shorte_plane(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "brupton_plane"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "brupton_plane"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "brupton_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "brupton_plane"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    shorte_plane(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void longdon_plane(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = nimba_hills");
  System.out.println("geolocation.east = north_jen_city");
  System.out.println("geolocation.south = west_jen_city");
  System.out.println("geolocation.west = shorte_plane");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nimba_hills"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nimba_hills"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nimba_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nimba_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    longdon_plane(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "north_jen_city"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "north_jen_city"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "north_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "north_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    longdon_plane(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "west_jen_city"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "west_jen_city"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "west_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "west_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    longdon_plane(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "shorte_plane"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "shorte_plane"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "shorte_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "shorte_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    longdon_plane(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void north_jen_city(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = serpa_forest");
  System.out.println("geolocation.east = chiffley_village");
  System.out.println("geolocation.south = jen_city_centre");
  System.out.println("geolocation.west = longdon_plane");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "serpa_forest"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "serpa_forest"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "serpa_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "serpa_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    north_jen_city(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "chiffley_village"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "chiffley_village"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "chiffley_village"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "chiffley_village"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    north_jen_city(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "jen_city_centre"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "jen_city_centre"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "jen_city_centre"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "jen_city_centre"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    north_jen_city(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "longdon_plane"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "longdon_plane"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "longdon_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "longdon_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    north_jen_city(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void chiffley_village(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = harvey_village");
  System.out.println("geolocation.east = kelna_forest");
  System.out.println("geolocation.south = east_jen_city");
  System.out.println("geolocation.west = north_jen_city");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "harvey_village"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "harvey_village"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "harvey_village"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "harvey_village"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    chiffley_village(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "kelna_forest"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "kelna_forest"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "kelna_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "kelna_forest"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    chiffley_village(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "east_jen_city"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "east_jen_city"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "east_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "east_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    chiffley_village(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "north_jen_city"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "north_jen_city"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "north_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "north_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    chiffley_village(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void kelna_forest(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = nambi_hills");
  System.out.println("geolocation.south = frena_district");
  System.out.println("geolocation.west = chiffley_village");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "nambi_hills"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "nambi_hills"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "nambi_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "nambi_hills"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    kelna_forest(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "frena_district"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "frena_district"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "frena_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "frena_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    kelna_forest(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "chiffley_village"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "chiffley_village"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "chiffley_village"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "chiffley_village"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    kelna_forest(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void brupton_plane(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = shorte_plane");
  System.out.println("geolocation.east = west_jen_city");
  System.out.println("geolocation.south = pahje_district");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "shorte_plane"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "shorte_plane"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "shorte_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "shorte_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    brupton_plane(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "west_jen_city"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "west_jen_city"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "west_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "west_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    brupton_plane(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "pahje_district"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "pahje_district"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "pahje_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "pahje_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    brupton_plane(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void west_jen_city(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = longdon_plane");
  System.out.println("geolocation.east = jen_city_centre");
  System.out.println("geolocation.south = mika_district");
  System.out.println("geolocation.west = brupton_plane");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "longdon_plane"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "longdon_plane"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "longdon_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "longdon_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    west_jen_city(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "jen_city_centre"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "jen_city_centre"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "jen_city_centre"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "jen_city_centre"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    west_jen_city(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mika_district"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mika_district"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mika_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mika_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    west_jen_city(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "brupton_plane"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "brupton_plane"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "brupton_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "brupton_plane"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    west_jen_city(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void jen_city_centre(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = north_jen_city");
  System.out.println("geolocation.east = east_jen_city");
  System.out.println("geolocation.south = south_jen_city");
  System.out.println("geolocation.west = west_jen_city");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "north_jen_city"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "north_jen_city"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "north_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "north_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    jen_city_centre(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "east_jen_city"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "east_jen_city"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "east_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "east_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    jen_city_centre(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "south_jen_city"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "south_jen_city"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "south_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "south_jen_city"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    jen_city_centre(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "west_jen_city"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "west_jen_city"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "west_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "west_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    jen_city_centre(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void east_jen_city(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = chiffley_village");
  System.out.println("geolocation.east = frena_district");
  System.out.println("geolocation.south = lucto_district");
  System.out.println("geolocation.west = jen_city_centre");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "chiffley_village"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "chiffley_village"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "chiffley_village"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "chiffley_village"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    east_jen_city(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "frena_district"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "frena_district"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "frena_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "frena_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    east_jen_city(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "lucto_district"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "lucto_district"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "lucto_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "lucto_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    east_jen_city(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "jen_city_centre"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "jen_city_centre"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "jen_city_centre"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "jen_city_centre"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    east_jen_city(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void frena_district(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = kelna_forest");
  System.out.println("geolocation.south = yana_district");
  System.out.println("geolocation.west = east_jen_city");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "kelna_forest"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "kelna_forest"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "kelna_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "kelna_forest"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    frena_district(args);
  }
  if(cmd.equals("mv-sneak.south")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "yana_district"; //South
  }
  else if(cmd.equals("mv-walk.south")) {
    load_mv_walk.main(new String[] { "args" });
    location = "yana_district"; //South
  }
  else if(cmd.equals("mv-sprint.south")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "yana_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "yana_district"; //South
  }
  else if(cmd.equals("mv-drive.south") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    frena_district(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "east_jen_city"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "east_jen_city"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "east_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "east_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    frena_district(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void pahje_district(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = brupton_plane");
  System.out.println("geolocation.east = mika_district");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "brupton_plane"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "brupton_plane"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "brupton_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "brupton_plane"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    pahje_district(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mika_district"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mika_district"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mika_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mika_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    pahje_district(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void mika_district(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = west_jen_city");
  System.out.println("geolocation.east = south_jen_city");
  System.out.println("geolocation.west = pahje_district");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "west_jen_city"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "west_jen_city"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "west_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "west_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mika_district(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "south_jen_city"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "south_jen_city"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "south_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "south_jen_city"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mika_district(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "pahje_district"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "pahje_district"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "pahje_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "pahje_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    mika_district(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void south_jen_city(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = jen_city_centre");
  System.out.println("geolocation.east = lucto_district");
  System.out.println("geolocation.west = mika_district");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "jen_city_centre"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "jen_city_centre"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "jen_city_centre"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "jen_city_centre"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    south_jen_city(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "lucto_district"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "lucto_district"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "lucto_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "lucto_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    south_jen_city(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "mika_district"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "mika_district"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "mika_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "mika_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    south_jen_city(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void lucto_district(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = east_jen_city");
  System.out.println("geolocation.east = yana_district");
  System.out.println("geolocation.west = south_jen_city");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "east_jen_city"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "east_jen_city"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "east_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "east_jen_city"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    lucto_district(args);
  }
  if(cmd.equals("mv-sneak.east")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "yana_district"; //East
  }
  else if(cmd.equals("mv-walk.east")) {
    load_mv_walk.main(new String[] { "args" });
    location = "yana_district"; //East
  }
  else if(cmd.equals("mv-sprint.east")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "yana_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "yana_district"; //East
  }
  else if(cmd.equals("mv-drive.east") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    lucto_district(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "south_jen_city"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "south_jen_city"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "south_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "south_jen_city"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    lucto_district(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

static void yana_district(String[] args) throws InterruptedException {
  System.out.println(" ");
  System.out.println("geolocation.current = " + location);
  System.out.println("geolocation.north = frena_district");
  System.out.println("geolocation.west = lucto_district");
  System.out.println("geolocation.next = ");
  cmd = input.next();

  if(cmd.equals("mv-sneak.north")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "frena_district"; //North
  }
  else if(cmd.equals("mv-walk.north")) {
    load_mv_walk.main(new String[] { "args" });
    location = "frena_district"; //North
  }
  else if(cmd.equals("mv-sprint.north")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "frena_district"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "frena_district"; //North
  }
  else if(cmd.equals("mv-drive.north") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    yana_district(args);
  }
  if(cmd.equals("mv-sneak.west")) {
    load_mv_sneak.main(new String[] { "args" });
    location = "lucto_district"; //West
  }
  else if(cmd.equals("mv-walk.west")) {
    load_mv_walk.main(new String[] { "args" });
    location = "lucto_district"; //West
  }
  else if(cmd.equals("mv-sprint.west")) {
    load_mv_sprint.main(new String[] { "args" });
    location = "lucto_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 1) {
    load_mv_drive.main(new String[] { "args" });
    location = "lucto_district"; //West
  }
  else if(cmd.equals("mv-drive.west") && car_keys == 0) {
    System.out.println("Scour the map to find the car keys to be able to drive.");
    yana_district(args);
  }
  else {
    commands.AskForHelp(args);
    //System.out.println("Unknown command, type '?' for a list of commands!");
  }

}

}
````