# Humans use a certain syntax called _Infix Notation_ when solving math problems. It is much more difficult to make a computer solve a math problem this way, however.

## Contents:
* Infix vs. Postfix
* Process
* Solving the Expression
* _How to Use in our Project_

The Shunting Yard algorithm was invented by Edsger Dijkstra. Its purpose is to make it easier for a computer to evaluate expressions by converting an expression from Infix Notation to either Postfix Notation or an Abstract Syntax Tree (our version converts to Postfix Notation).

When using Infix Notation, the operators go in between their operands. This is the standard notation used by humans to read and write math problems. It is difficult to say the same for a computer, however.

The Shunting Yard algorithm rearranges a problem in Infix Notation into something more easily solvable by a computer: Postfix Notation

### Infix vs. Postfix

In Infix Notation, operators are written between their operands:

`8 * 9 + 6`

In Postfix Notation, operators are written after their operands (i.e. the second operand and operator switch their position from Infix Notation:

`8 9 * 6 +`

More details on how Postfix Notation is solved below
## Process

**The job of the Shunting Yard algorithm is to convert an expression written in Infix Notation to another notation that is easier to read. In this case, we will convert Infix Notation to Postfix Notation**

The algorithm has dependencies. These must be present for the algorithm to run. Thankfully, these dependencies are super easy to add:
* an operator stack to temporarily store operators (an Array)
* an output queue to store all numbers and operators after rearranging is completed (also an Array)
* an 'answers' Array to help evaluate the expression after the algorithm converts it (also an Array)

### The process is as follows:
Loop through each token (numbers, operators, whitespace, etc.)
**Loop:**
1. Of course, ignore whitespace. In our version of the algorithm, the program removes whitespace completely so it does not have to be bothered with later.
2. There are some notation errors in equations that can happen like an incomplete pair of parentheses. If these notation error occur, let the user know of the error and have them try typing the expression again. If no errors are found, the system can move on.
3. If the token is a digit, go through the characters following it in case that digit is part of a multiple-digit number. After finding the rest of the digits of the number, append the entire number into the `output_queue`
3. If the token is or represents a mathematical function like a trigonometric function, immediately push it to the operator stack. There are many mathematical functions out there, and therefore extra lines of code may be necessary to accommodate these functions, especially for functions that are defined in text using multiple letters like sin(), cos(), and tan().
4. If the token is an operator that is NOT a grouping element (parentheses, brackets):  
   a. Relocate the last operator in the operator stack to the output queue **while** it is not a parenthesis and has greater precedence than the current token in question (which has already been proven to be an operator) according to the Order of Operations. Continue doing this until the last operator in the operator stack no longer complies with the conditions listed above.
5. After the loop above has completed, finally push the current token into the operator stack.  
NOTE: Support for unary operators require extra lines of code.  
6. If the token is a left grouping element ("(" or "["), immediately push it to the operator stack. The possible error of a missing right counterpart should have already been resolved in step 2, so no need to worry about that here.
8. If the token is a right grouping element (")" or "]"), relocate the operator or function in the last index of the operator stack. Continue doing this until the token's left grouping element is met. Then, discard that grouping element once encountered. If the other element of the grouping pair is not found, a grouping pair may be mismatched.

**When the Loop ends (in other words, if all tokens in the inputted expression have been read):**
9. If the operator stack is still not empty, relocate all operators from the operator stack to the output queue, starting from the highest index (the back)

## Example
### 7+2^(4*3-[8/2])

Step | Token in Question | Output Queue  | Operator Stack | Action Taken 
---- | ----------------- | ------------- | -------------- | ------------ 
1    | 7                 | 7             |                | Append 7 to output queue
2    | +                 | 7             | +              | Append "+" to operator stack
3    | 2                 | 7 2           | +              | Append 2 to output queue
4    | ^                 | 7 2           | + ^            | Because "^" has greater precedence than "+", append "^" to operator stack
5    | (                 | 7 2           | + ^ (          | Append "(" to operator stack
6    | 4                 | 7 2 4         | + ^ (          | Append 4 to output queue
7    | *                 | 7 2 4         | + ^ ( *        | Because "(" is the last element in the operator stack, append "*" to operator stack
8    | 3                 | 7 2 4 3       | + ^ ( *        | Append 3 to output queue
9    | -                 | 7 2 4 3 *     | + ^ ( -        | Because "-" has less precedence than "\*", relocate "*" to output queue and append "-" to operator stack
10   | [                 | 7 2 4 3 *     | + ^ ( - [      | Append "[" to operator stack
11   | 8                 | 7 2 4 3 * 8   | + ^ ( - [      | Append 8 to output queue
12   | /                 | 7 2 4 3 * 8   | + ^ ( - [ /    | Because "[" is the last element in the operator stack, append "/" to  operator stack
12   | 2                 | 7 2 4 3 * 8 2 | + ^ ( - [ /    | Append 2 to output queue
13   | ]                 | 7 2 4 3 * 8 2 / | + ^ ( -      | Starting from the last index, relocate all operators from operator stack and append them to output queue until "[" is met. Discard "["
14   | )                 | 7 2 4 3 * 8 2 / - | + ^        | Starting from the last index, relocate all operators from operator stack and append them to output queue until "(" is met. Discard "("
15   | *no more tokens*  | 7 2 4 3 * 8 2 / - ^ + |        | No more tokens available. Starting from the last index, relocate all operators from operator stack and append them to output queue

### 7+2^(4*3-[8/2]) in postfix notation is *7 2 4 3 \* 8 2 / - ^ +*.

## Solving the Expression
Humans would solve the expression above in Infix Notation like so:

### 7+2^(4*3-[8/2])
Step | Action to Take | New Expression 
---- | -------------- | --------------
1    | [8/2]          | 7+2^(4*3-[4])
2    | 4*3            | 7+2^(12-[4])
3    | (12-[4])       | 7+2^(8)
4    | 2^(8)          | 7+256
5    | 7+256          | 263

However, computers can't be programmed to do Infix Notation that easily. After applying the Shunting Yard algorithm, the computer will take the resulting postfix expression and solve it in this manner:

Loop through all tokens in the output queue:
1. If the token is a number, append it to answers
2. If the token is an operator or function, remove the last two numbers in 'answers,' apply the operator to those values, and append the resulting value to 'answers.'  
   Extra lines of code are necessary to accommodate unary operators and functions that do not take in two values (like cos()).

Once the loop is complete, there should only be one remaining number in 'answers,' which is the answer to the expression in question. If not, an error has occurred somewhere.

Remember, here is the expression the computer is trying to solve:
### 7 2 4 3 * 8 2 / - ^ +
Step | Token | Answer/s       | Action Taken
---- | ----- | -------------- | ------------
1    | 7     | 7              | Append 7 to answers
2    | 2     | 7 2            | Append 2 to answers
3    | 4     | 7 2 4          | Append 4 to answers
4    | 3     | 7 2 4 3        | Append 3 to answers
5    | *     | 7 2 12         | Remove 4 and 3 from answers. Apply "*" to 4 and 3 (4*3=12) and append the result into answers.
6    | 8     | 7 2 12 8       | Append 8 to answers
7    | 2     | 7 2 12 8 2     | Append 2 to answers
8    | /     | 7 2 12 4       | Remove 8 and 2 from answers. Apply "/" to 8 and 2 (8/2=4) and append the result into answers.
9    | -     | 7 2 8          | Remove 12 and 4 from answers. Apply "*" to 12 and 4 (12-4=8) and append the result into answers.
10   | ^     | 7 256          | Remove 2 and 8 from answers. Apply "^" to 2 and 8 (2^8=256) and append the result into answers.
11   | +     | 263            | Remove 7 and 256 from answers. Apply "+" to 7 and 256 (7+256=263) and append the result into answers.

Both expressions were written and solved in different ways, but they both equal 263. However, the second way, after applying the Shunting Yard Algorithm, can be solved more easily with code.

## Using the Algorithm in Our Project
1. After downloading the project files and opening the project in Godot, open `Algorithms/Shunting Yard Algorithm.tscn`
2. Run the project scene
3. Type an expression and see it solved!

### What is Currently supported in the Latest Version of Our Shunting Yard Algorithm?
* Addition, Subtraction, Multiplication, Division
* Exponents
* Parentheses and Brackets for grouping
* Unary operator `-` (makes numbers negative)
* Follows Order of Operations

More to come in future versions of the algorithm!