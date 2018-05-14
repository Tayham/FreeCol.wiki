1. Determine if the class is worth refactoring/testing (using the references to the class as the gauge) and document decision for future reference. View [Packages Per Member](https://github.com/Tayham/FreeCol/wiki/Packages-Per-Member).
2. Refactor variable and function names to gain a better understanding of the class and its functions  
3. Extract methods (if cyclomatic complexity is high) to make it easier to make later test cases  
4. Clean-up dead code and see if any code is accidental dead code
5. Generate test cases with code pro (if feasible) and try to get high code coverage 
6. Fix issues with test cases and make sure to update any documents that are necessary 