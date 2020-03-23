## Goal
To create a Matrix class that supports basic matrix operations with simple and efficient implementations.
## Functionality
### Operations/Properties
- [x] REF(Row Echelon Form)
- [x] RREF(Reduced Row Echelon Form)
- [x] Determinant
- [ ] Inverse
- [x] Transpose
- [ ] Matrix Addition, Subtraction
- [x] Matrix Multiplication
- [ ] Solving Linear Systems
### Implementation Details
* [REF](https://en.wikipedia.org/wiki/Row_echelon_form) and [RREF](https://en.wikipedia.org/wiki/Row_echelon_form): Perform Gaussian elimination with row operations. 
1. Start at the top row, leftmost column element.
2. Identify pivot(non-zero element). Start with current row and column, if encounter 0, check current column first (swap rows if needed), if found zero-column, try next column and repeat.
4. (Reduced) Divide all elements in current row by the pivot. (makes pivot = 1)
5. Use current row to eliminate other rows (REF only eliminates rows below the current row)
6. Repeat 1-5 for all rows

* Determinant: 
1. Obtain REF of the given matrix and calculate the product of the left diagonal. 
2. Apply the sign based on the parity(number of swaps performed while obtaining REF).
* Merge: (two matrices): not a direct functionality, but may be useful for some operations
* Inverse: do not consider left and right inverses for now. i.e. only square matrices have inverse.