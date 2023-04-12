
# Magic Square Solver
Welcome to the Magic-Square-solver wiki!  
This code generates all permutations of numbers from 1 to n^2 for an n x n magic square. It then checks each permutation to see if it forms a valid magic square.

## How it works
The code starts by asking the user to input the size of the magic square (n). It then generates all permutations of numbers from 1 to n^2 using the itertools.permutations function. For each permutation, the code constructs a magic square by filling in the rows one by one with the numbers from the permutation.

Once a magic square has been constructed, the code checks if it is valid by calling the cek function. This function checks if all rows, columns, and diagonals sum to the same number. If they do, then the magic square is valid and is added to a list of solutions.

After all permutations have been checked, the code prints out the total number of solutions that were found.

## Time complexity
The time complexity of generating all permutations is O(n!), where n is the number of elements being permuted. In this case, n is equal to n^2, so the time complexity of generating all permutations is O((n^2)!).

The time complexity of checking if a permutation forms a valid magic square is O(n^2), since it involves summing up all the rows, columns, and diagonals. Therefore, the overall time complexity of this algorithm is O((n^2)! * n^2). This means that the algorithm will become very slow for larger values of n.