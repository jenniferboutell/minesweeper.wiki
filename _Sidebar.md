Next Meeting: Tomorrow January 23, 7:00 PM

To Do:

Note: Unit tests to be done in Pytest
Unit Test - Hint Producing Code Function Method: Darence
Maybe - Unit Test - Minefield Formatting: Darence

Solution: Using JP's Solution
Unit Tests not assigned to Darence
(reading dimensions line, reading grid specifications into list of lists, loop function - read, translate, write out)

Input Generator Program: Jennifer
Packaging and readme: Jennifer
Repository and wiki maintenance: Jennifer

Issue: Readgridspec and writegrid both take a file handle, but the way writegrid uses it is to call the write method of the output file handle. For the readgridspec, it's calling the readline() method of input file. What we could probably do is do a mock file handle that defines a readline method and a write method, such that the mock file handle contains just the raw multiline string itself. The downside to this approach is that the more you mock it out, the more it's not representing the actual thing you're testing. (Creating a class mockfilehandle that has a readline method and write method) 
