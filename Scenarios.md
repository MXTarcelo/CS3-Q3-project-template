# Scenario Example

## Scenario 1 (Function 1, 6): Start a match between the user and the computer (Plain scenario example)
1. Create an instance of a match with the player 1 profile against the computer
2. Player 1 sets their chosen move
3. Computer sets a random move
4. Match determines who wins the round and allocates a point
5. Match checks if a winner can be determined based on the points and number of rounds played
   - If no, repeat from 2
   - If yes, declare a winner
6. Update player profile to indicate win/loss


## Scenario 1-A: Start a match between the user and the computer (Scenario with equivalent code example)
| Written step | Code equivalent |
| --- | --- |
| 1. Create an instance of a match with the player 1 profile against the computer | match =  Match(p1, comp) |
| 2. Player 1 sets their chosen move to Rock | p1.setMove(rock) |
| 3. Computer sets a random move and chooses Scissors | comp.setMove("random") -> scissors |
| 4. Match determines that Player 1 wins the round and allocates a point | match.play_round() |
| 5. Match checks if a winner can be determined and finds the points insufficient | match.declare_winner() -> None |
| 2. Player 1 sets their chosen move to Paper | p1.setMove(paper) |
| 3. Computer sets a random move and chooses Rock | comp.setMove("random") -> rock |
| 4. Match determines that Player 1 wins the round and allocates a point | match.play_round() |
| 5. Match checks if a winner can be determined and finds the points insufficient | match.declare_winner() -> p1 |
| 6. Update player profile to indicate win/loss | p1.add_record(True) |
