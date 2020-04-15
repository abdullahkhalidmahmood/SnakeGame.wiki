Welcome to the SnakeGame wiki! 🐍 

# Game Overview

The classic snake is a common video game name which had millions of people addicted to it whether it’s your computer or your smart phone. The game out in the late 90’s from an arcade board game. The main objective of this game is to feed the snake as it grows at various locations avoiding obstacles along the way. The snake game became quite popular when it came out in the early Nokia cell phones with different difficulty levels such as easy mode, medium mode and hard mode. Each mode making the speed of the snake faster and the food becoming smaller. Later on, the game also had different gaming arenas such as unbounded mode did not result in snake dying even if it hits the wall whereas bounded mode would kill the snake if it hits the wall and the player receives their final score on the screen.

# Project Details

## Current state of the program
The basic function of the program was considered complete except it does not show the final score to the player after the player lose the game and before the program being closed.


## Functional Issues
1. The pause of the game by clicking on the game windows doesn't pause the food count down timing.
2. The game closed before showing the score get by the player.

## Extension Ideas
1. Add background color to the game.
2. Increase stage selection.
3. Add in some background music.
4. Make a count down timer showing in the windows.
5. Make a real time score viewer.

## Coding Standards 

### 1.  Limit the use of global
Global variables could lead to difficulty during debugging or causes error. Do not use it unless necessary.

### 2.   Commenting the code
Use XML documentation comments indicated by triple slashes. For example:
```c#
/// <summary>
/// This is the comment
/// <summary>
```

### 3. Naming conventions
Use only **PascalCase** and **camelCase** notation. Do use noun phrase for naming, for example shape instead of shapes. 
|Object|Notation|Do|Don't|
|---|---|---|---|
|Class/Method|PascalCase|public class LoginActivity { }|public class login_Activity { }|
|Constructor|PascalCase|public class UserAccount { }|public class user_account { }|
|Local variables|camelCase|string lastName;|string LastName;|
|Field name|camelCase|private DateTime currentDate;|private DateTime current_date;|
|Properties|PascalCase|public int BallCount { }| public int ballCount { }|
|Enum type|PascalCase|enum WeekDays { }|enum weekdays { }|

**Avoid** using Hungarian notation, Screaming Caps, Abbreviation, Underscore in any identifiers.
|Identification Type|Examples|
|---|---|
|Hungarian|int iNumber, string strName|
|Screaming Caps| int AGE, string Name|
|Abbreviation|User usrGrp, Project empProj|
|Underscore|DateTime expired_date|

### 4. Indentation 
* There must be a space after giving comma between arguments or parameters. Give space before and after arithmetic symbols to make it much readable.

   _Name("Abdullah",[space] "Sharonne",[space] "Yeat")_   
   ```
   Name("Abdullah, "Sharonne", "Yeat");
   ```
   _age[space] = [space]2 [space]+[space] 1;_
   ```c#
   age = 2 + 1;
   ```

* Each nested block should have proper indentation and spacing. 
* All the braces should start from a new line, code following start from new line after the brace.
```C#
   namespace Project  
   {  
      class SnakeGame  
      {  
         public string food, wall;  

         public SnakeGame()  
         {  
            food = "Banana";
            wall = "Brick";  
         }  
      }  
   }  
```


