# Reflection – AI Number Program Lab

##  Student Name:
Emily Morris

##  GitHub Repository Link:
https://github.com/Sylvian-Emily/cmsc115-unit8-lab2

## Iteration 1

What the AI code does:
-The AI generated code created the same base method that just returned 0 with no code body.

Tests passed/failed:
-All tests failed. None passed.

What surprised you:
-What surprised me was the lack of actual code when prompting the AI as directed by the assignment instructions.

Commit message:
-Iteration 1; AI-generated implementation.

---

## Iteration 2

What changed:
-The next iteration of the AI-generated code gave an actual method body to run the program with, instead
of just returning 0 with a note to make a body.

What improved:
-Three tests passed, working and giving the expected result for each test. It initialized an int for the largest
value and made a proper for loop to work through an array.

What still failed and why:
-The testEmptyArray still failed because the code tries to initialize the largest value with values[0] which in an empty
uninitialized array returns an out-of-bounds error.

Commit message:
-Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
-The AI-generated code added an if statement before initializing the int largest that checks to see if values.length == 0.
This returns Integer.MIN_VALUE when the array is empty.

What was fixed:
-The fix was an if condition to check for an empty array and return the Java built in Integer.MIN_VALUE instead of the
out-of-bounds error.

What you learned:
-The AI can write a code faster to increase development, but you need to be very specific with what you want and every
edge case you may run into. Otherwise, the AI will write basic codes you need to go back and modify to check and avoid
possible edge cases.

Commit message:
-Iteration 3: final version passing all tests

---

## Final Reflection

- How did AI responses change across prompts?
  The AI started out with basic empty method classes at first and then developed more of the code body with each
  additional prompt.
- How did testing affect your changes?
  Testing allowed me to see what parts of the code still needed developing to deal with edge cases, null inputs, and
  empty strings. This when using AI will help guide development and additional changes when coding.
- What did version control help you understand?
  Version control helped me understand the importance of tracking changes during the development process. Rather than
  simply overwriting my existing code, version control allowed me to maintain a history of the modifications, compare
  different versions, and revert to previous versions if an error was introduced.