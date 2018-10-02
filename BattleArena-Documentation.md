# Battle Arena Documentation

 Jordon Cotton

 s188044

 Introduction to C++

 Prog101

## I. Requirements Documentation

**1**. Description of problem

  **Name**: Battle Arena Game
  
  **Problem statement**:
    For this project I have made a game that will take in two characters including there health and power.
  Using these three things it will print to the screen the heros fighting(causing damage) then giving you a winner at the end
  There are 6 files the Game.h, Stack.h, Hero.h, Game.cpp, Hero.cpp, Main.cpp, Stack.cpp.  Seperating the files will allow to work
  easily and will be able to maneuver through each file.
  
  **Problem Specification**:
- The first hero from team 1 attacks a randomly selected member from team 2
  The strength of the attack is a random value between the minimum and maximum attack value.
  - A message similar to the following is displayed:
  “Iron Man attacks Captain America with Unibeam and inflicts 18 damage”
  (replacing the hero and attack names with the appropriate values).
- The health of the defending hero is decreased by the appropriate amount.
  - The first hero from team 2 attacks a randomly selected member from team 1.
- Attack strength and output message are handled in the same way.
- The remaining heroes from each team then alternate. I.e., hero 2 from team 1, then hero 2 from team 2, then hero 3 from team 1, and so on.
- If any hero dies during an attack, a message to this effect is written to the console.
- When all heroes have finished attacking, each team array is sorted. Heroes are arranged in the array in descending order according to health.
- If all heroes in a team have died, a ‘Game Over’ message is written to the console. This message will say which team has won.
- The game is paused until the user presses ‘enter’.
- If the game is not over, the loop begins again.
  
## 1.1 Input Information

N/A

## 1.3 Output Information

The output will have two heros from a movie fight each other and will output there health, power and the heros name all at once and will come out with someone dead and a winner.

## 1.4 User Interface Information

- The only source of interaction the user needs to do is just press continue to restart and debug again to see who will win next.

![User Interface gif](https://media.giphy.com/media/238t2sv5JBDdNQFxuM/giphy.gif)

# Design Documentation

**1**.  System Architecture Description
Click here to view PDF architecture
file:///C:/Users/jordo/AppData/Local/Packages/Microsoft.MicrosoftEdge_8wekyb3d8bbwe/TempState/Downloads/Untitled%20presentation.pdf
