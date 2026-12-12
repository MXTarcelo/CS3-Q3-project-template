# System Design Document (SDD) Example

## Title: Rock Paper Scissors App

## System Overview
### UML Class Diagram
<img width="482" height="475" alt="diagram (1)" src="https://github.com/user-attachments/assets/9a96e6da-0a23-469e-b5f5-83b677a0e216" />

### Interface Description
1. Home screen  
   Shows option input for different game modes or settings/functions

```
Welcome to Rock Paper Sciessors!
Player 1: null
Player 2: null
Best of: 3

Choose from the following:
1. One player mode
2. Two player mode
3. Change settings
4. Exit
```
2. One player mode screen  
   ...
3. Two player mode screen  
   ...
4. Change settings screen  
   ...

### Error Handling and Edge Cases
1. No profile loaded when starting a game  
   User will be redirected to a profile creation menu before proceeding to game.
2. Repeated ties that do not end a game  
   ...
3. Best of is set to a value lower than 1  
   ...
