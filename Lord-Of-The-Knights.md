We have a board game (for a player) that uses a chess board with n × n squares, for a N variable. Initially some of the squares of the board are occupied with chess horses 1 (not More than one per box). There are also extra horses that can be located in any of the
Free squares of the board in order to ensure that all squares of the board are covered; A box is considered covered if it is occupied or if it is threatened by any of the horses
Located (respecting the movements allowed for a chess horse 1). Pre-placed parts
They can not be moved and there is no limit to the number of extra pieces used.
It is asked to write an algorithm that takes the dimensions of the board and the horses preubicados and to solve
The problem using as few extra horses as possible. If there is more than one optimal solution, the
Algorithm can return any of them. It is requested to use the technique of Backtracking and to elaborate pruning
And strategies to improve execution times; These should be appropriately documented
In the report.
Input format: The first line consists of two values ​​(separated by a space) n and k, where n
Is a positive integer that indicates the number of rows (and columns) of the board and k is a nonnegative integer
Which indicates the number of horses pre-placed on the board. This line is followed by k lines, one for
Each horse, each line containing two integers f and c (both between 1 and n and separated by a space)
Indicating the position (row and column, respectively) of the horse in question.
Output Format: The first line of the output must contain a number m indicating the amount of
Extra horses used in the solution. This line should be followed by lines, one for each horse
Extra used, each line containing two integers f and c (both between 1 and n and separated by a space)
Indicating the position (row and column, respectively) of the horse in question.