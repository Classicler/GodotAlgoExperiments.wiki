# Humans use a certain syntax called _Infix Notation_ when solving math problems. It is much more difficult to make a computer solve a math problem this way, however.

The Shunting Yard algorithm was invented by Edsger Dijkstra. Its purpose is to make it easier for computer to evaluate expressions by converting an expression from Infix Notation to either Postfix Notation or an Abstract Syntax Tree (our version converts to Postfix Notation).

When using Infix Notation, the operators go in between its operands. This is the standard notation used by humans to read and write math problems. It is difficult to say the same for a computer, however.

The Shunting Yard algorithm rearranges a problem in Infix Notation into something more easily programmable.

## Process

**The job of the Shunting Yard algorithm is to convert an expression written in Infix Notation to another notation that is easier to read. In this case, we will convert Infix Notation to Postfix Notation**

The algorithm has dependencies. These must be present for the algorithm to run. Thankfully, these dependencies are super easy to add:
* an operator stack to temporarily store operators (an Array)
* an output queue to store all numbers and operators after rearranging is completed (an Array)
* an Array to help evaluate the expression after the algorithm converts it

### The process is as follows:
Loop through each token (numbers, operators, whitespace, etc.)
**Loop:**
1. Of course, ignore whitespace.
2. If the token is a number, immediately push it to the output queue. Support for multi-digit numbers and decimal numbers require extra lines of code.
3. If the token is or represents a mathematical function, immediately push it to the operator stack. There are many mathematical functions out there, and therefore extra lines of code may be necessary to accommodate these functions.
3. If the token is an operator that is NOT a grouping element (parentheses, brackets):  
   a. Relocate the last operator in the operator stack to the output queue **while** it is not a parenthesis and has greater precedence than the current token in question (which has already been proven to be an operator) according to the Order of Operations. Continue doing this until the last operator in the operator stack no longer complies with the conditions listed above.  
   b. After the loop above has completed, finally push the current token into the operator stack.  
   NOTE: Support for unary operators require extra lines of code.  
4. If the token is a left grouping element ("(" or "["), immediately push it to the operator stack. 
5. If the token is a right grouping element (")" or "]"), relocate the operator or function in the last index of the operator stack. Continue doing this until the token's left grouping element is met. Then, discard that grouping element once encountered. If the other element of the grouping pair is not found, a grouping pair may be mismatched.

**When the Loop ends (in other words, if all tokens in the inputted expression have been read):**
1. If the operator stack is still not empty, relocate all operators from the operator stack to the output queue, starting from the highest index.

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
15   | *no more tokens*  | 7 2 4 3 * 8 2 / - + ^ |        | No more tokens available. Relocate all operators from operator stack and append them to output queue

### *7+2^(4\*3-[8/2])* in postfix notation is *7 2 4 3 \* 8 2 / - + ^*.

