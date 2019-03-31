* This is present in matchStr().
* It is used to check to see if an NFA works on a string, returning either true or false.
* Makes instance of Shunting's Algorthim change infix expression to postfix.
* Makes instance of Thompson's Constructor to create NFA for postfix expression.
* Create new instance of set() for current and next set.
* Add NFA's initial state to current set.
* Loops through strings and states to check if the state's label is equal to the character in the string.
* Once this is done set nextSet() is empty.
* Then returns accept state is in current set.


