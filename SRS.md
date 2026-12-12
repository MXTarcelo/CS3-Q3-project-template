# Software Requirements Specification (SRS) Document (Example)

## Introduction
### Title: Rock Paper Scissors App
### Purpose
To allow users to play a simple rock paper scissors game either against a computer or against another player. Additional game modes are also featured to provide more dynamic gameplay experiences.

### Scope
The application will be a simple text-based application in the console, played locally by one or two players on a single keyboard. The application will include the saving of profiles of the different users, keeping records of win streaks and other details.

## Specific Requirements

### User Stories (What are examples of roles and the things they would do in that role?)
- As a game manager, I would want to be able to change the number of rounds each match
- As a game manager, I would want to be able to see a summary record of all players and matches
- As a game manager, ...
- As a player, I would want to be able to play against the computer
- As a player, ...

### Functionality (What are the functions of the applications i.e. What can the application do? Based on user stories)
1. One player mode  
   The application allows the user to play rock paper scissors against the computer. Rounds are played one after the other until the best of x (as indicated in the settings) are met.
2. Two player mode  
   ...
3. Change settings  
   ...
4. Create new move  
   ...
5. Create player profile  
   ...
6. Load player profile  
   ...

### Usability (What are features that assist the user i.e. How does the application help the user avoid mistakes?)
1. Setting visibility  
   The application ensures easy visibility of setting details, such as current set number of rounds and currently loaded profiles for player 1 and player 2
2. Auto profile update  
   ...

### Validation Requirements (What are certain rules with regards to the submission and access of data)
- The majority of menu navigation is done through integer input
- Access to player profile requires a 6 character password
- Player profiles with the same name are not allowed
