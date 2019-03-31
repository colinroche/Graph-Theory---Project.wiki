This is present in thompsonCompiler().
This compiler is used to compile a postfix expression and make an NFA of it.
The compiler checks if the character in the postfix expression is an operation character.
Operation Characters - '*','.','|'.
If the character is a normal character and NFA for that character is created and added to the stack.
If the character is a '*', only one NFA is pop from the stack.
The new accept and initial states are created and joined to the NFA's old initial and accept states.
Connect new initial state to new accept state and the new accept state old initial state.
Then add new NFA to stack.

 