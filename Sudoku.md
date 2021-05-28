``````# Sudoku

***

The project is a sudoku solver. It solves the sudoku with input in file (examples are presented) using backtracking.

The pseudo-code for the solver is next:

SOLVE(grid) {
  find an empty cell
  if there are no empty cells:
     return True
  initialize coordinates x and y of an empty cell

  for i:=1 to 9 do
      if it is safe to place i to empty cell:
          place i to empty cell
          if SOLVE(grid):
              return True
          else:
              make cell empty again
   return False
}