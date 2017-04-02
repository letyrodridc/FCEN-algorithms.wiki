### Problem

We have a board game (for a player) that uses a chess board with n × n squares, for N variable. 
Initially, some of the squares of the board are occupied with one chess knight (not more than one per box). There are also extra knights that can be located in any of the free squares of the board to ensure that all squares of the board are covered. 
A box is considered covered if it is occupied or if it is threatened by any of the knights located (respecting the movements allowed for a chess knight). 
Previously located parts can not be moved and there is no limit to the number of extra pieces used.
It is asked to write an algorithm that takes the dimensions of the board and the knights and to solve the problem using as few extra knights as possible. If there is more than one optimal solution, the algorithm can return any of them. It is requested to use the technique of Backtracking and to elaborate pruning and strategies to improve execution times; these should be appropriately documented in the report.

Input format: The first line consists of two values ​​(separated by a space) n and k, where n is a positive integer that indicates the number of rows (and columns) of the board and k is a non-negative integer that indicates the number of knights pre-placed on the board. This line is followed by k lines, one for each knight, each line containing two integers f and c (both between 1 and n and separated by a space) indicating the position (row and column, respectively) of the knight in question.

Output Format: The first line of the output must contain a number m indicating the number of extra knights used in the solution. This line should be followed by lines, one for each knight extra used, each line containing two integers f and c (both between 1 and n and separated by a space) indicating the position (row and column, respectively) of the knight in question.

### Solution

Backtracking implementation of the solution using tree pruning to speed up computation.
