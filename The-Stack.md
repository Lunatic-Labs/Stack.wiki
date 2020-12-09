**The Problem:**

The problem of creating and implementing a Stack data structure in C++ was solved during this project. This project also uses the stack to convert an infix equation to a postfix equation. This also uses the stack to validate XML code files to tell whether their syntax has an error in it or not. Lastly, this project also implements a logger to log all of the outputs of the XML validation file or the InfixToPostfix file to the console.

**The Features:**

The way I went about solving this project was by first creating a list of everything I needed to implement in my code. Then I started with an LStack.hpp file which contains all of my functions that the Stack will incorporate. Once I listed the functions I needed I created an LStack.cpp which contains all of my code for creating the functionalities of the stack.

**The Functionalities:**

* LStack() - this initializes the stack
* ~LStack() - this will destory the stack
* Size() - this tells me the size of my stack
* Push() - this pushes items onto the stack
* Pop() - this will pull items off the stack
* Top() - this will tell me the item at the top of the stack
* IsEmpty() - tells whether the stack is empty or not
* PrettyPrint() - this will print this stack out neatly
* IsOdd() - this tells us whether a number is odd or not

**Description:**
If the user runs the InfixToPostfix.cpp file they will be prompted to input an infix equation and the program will output the total of the numbers in the equation added up and the postfix notation of the equation.

If the user runs the Validate.cpp file they will be prompted to input the file name of their XML file they want to validate. The program will then output if the syntax is correct or not.

If the user runs the main.cpp file they will see a pre-programmed stack that I implemented to make sure the stack was functioning correctly.





 

