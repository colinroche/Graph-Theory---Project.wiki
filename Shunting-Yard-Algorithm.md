* This method takes the infix expression that the user has entered and converts it to postfix expression.
* It does this by reading in the expression one character at a time and checking to see if it is an operation character, just a normal character or a bracket.
* The operation characters include - '*', '.', '|'.
* The normal characters would be either an alphabetical or numeric character. 
* If the character is an open bracket it is added to the stack.
* If it is a closing bracket, it adds the end of the stack to postfix until the open bracket is found.
* Removes open bracket from the stack
* If operation character and prefix is greater then last operation character on the stack, add it to end of the stack to postfix.
* If it's a normal character just add it to postfix.
* Pop all the characters of the stack and output them to get the postfix.
