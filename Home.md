Your team should provide an 'official' team solution to the Minesweeper warmup/readiness assignment. Compare individual solutions then produce an official team solution. It can be a combination of the code from individual solutions, a single individual solution, or something brand new.

## Additional Details

* Produce a modular solution that is easily testable
* Use Docstring comments for all code
* Your solution should be produced in PyCharm

In addition to the team solution specified above, the team should write an **input generating program** whose output can be used as input to test your solutions. Place this in a project of its own. This program does not require unit tests or Docstring comments.
**Build unit tests to test your team solution**. Incorporate the results from your input generator into your unit tests as you deem necessary. Your tests should cover all edge cases (minimums, maximums) as well as some general cases. Recall that the input to the program will be well-formed so you are not required to test for invalid data.

There should be individual test methods for each case you test.
* Include tests to ensure you can properly read in the rows, columns, and data for a single minefield.
* Include tests that validate your hint producing code/function/method.
* Include tests that validate output for a given minefield is formatted properly.
* Be sure and name your test methods so they describe the test.

Finally, include a readme.txt file as part of your submission that lists
* all team member names
* an estimate of how much time it took you to complete all deliverables
* any shortcomings your solution has
There should be a single submission per team. Choose someone to submit that will make sure all required items are included in your submission and it is submitted on time. All contents should be placed in a zip file named TeamNameMinesweeper, where TeamName is a name you choose for your team :-).

To summarize what you will submit:
* Place all items in a zip file named TeamNameMinesweeper
* readme.txt
* official solution (which contains unit tests) -- place in an appropriately named PyCharm project folder
* input generator solution -- this can be in the same project folder or a separate one if you wish (just be sure and name the source file(s) so it is clear they are used to generate input
* a capture of the results of running your unit tests
* minesweeper_input.txt: This is a robust input file you built using your input generator program. It should include as many edge cases as you can think of. You are welcome to model the input file provided on the warmup/readiness assignment (note that it was produced by an input generating program)
* minesweeper_output.txt: This is a capture of the output produced from running your robust input file (minesweeper_input.txt) against your team solution
