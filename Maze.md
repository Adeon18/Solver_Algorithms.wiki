For realization for the maze solver class ```Maze``` is created.
It has 8 functions.


```__init___``` takes the name of the file with the maze and the visualization parameter which is set to True by default.

The file with maze should have the next structure:
    * the starting position is marked as ```-1```, AssertionError if not found;
    * the ending position is marked as ```2```, AssertionError if not found;  
    * the walls are marked as ```1```;
    * the empty position is marked as ```0```.

Here is an example:
```
1 -1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
1 0 1 1 0 0 0 0 0 1 0 0 0 1 0 1
1 0 0 1 0 1 1 1 0 0 0 1 0 1 0 1
1 1 0 1 0 0 0 1 1 0 1 0 0 1 0 1
1 0 0 0 0 1 0 1 0 0 1 0 1 0 0 1
1 0 1 0 1 0 0 1 1 1 1 1 0 1 0 1
1 0 1 1 1 0 1 1 0 0 0 0 0 0 0 1
1 0 0 0 1 1 1 0 0 1 0 1 0 1 1 1
1 0 1 0 1 0 0 0 1 1 0 1 0 1 0 1
1 0 1 0 1 0 1 1 0 0 1 0 0 0 0 1
1 0 1 0 1 0 0 0 1 0 1 1 0 1 1 1
1 0 1 1 1 1 1 0 0 0 1 0 0 0 0 1
1 0 0 0 0 0 1 1 1 0 1 0 1 1 0 1
1 1 1 0 1 0 1 0 1 0 1 0 1 0 0 1
1 0 0 0 1 0 0 0 0 0 1 0 0 1 0 2
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

```__init___``` function uses ```_build_maze``` to define the attributes of the class.

```_build_maze``` read the given file, creates a list of lists to save all the columns and rows of the maze; when ```-1``` or ```2``` is found it assigns this positions to ```self._start``` and ```self._end``` in accordance.

***
The main function that actually solves the maze is ```find_path```.

Starting from the starting position, the algorithm selects the following steps as follows: **up, right, down, and left**.
The step is considered valid if the indexes are within the maze scope and the cell is free.

After making the step, the correct cell is added to the _**stack**_, and the ```_mark_path``` function marks this cell as a _path_ to the exit.
If following this path the algorithm comes to a **standstill** (meaning that there are no valid moves up, right, down, or left), removing cells from the stack, we go back until there is another way. While returning back, all cells in the path that did not lead to the finish are marked as _tried_ by the ```_mark_tried``` function.

The algorithm is repeated until a _finish is found_ or the algorithm returns to the _starting position_, for which there are no valid steps left; in that case - the maze is not solved.
                                                                       
If the visualization parameter is set to True, then at each step of the move selection the corresponding cell is marked with pink color when passing and grey if returning back.