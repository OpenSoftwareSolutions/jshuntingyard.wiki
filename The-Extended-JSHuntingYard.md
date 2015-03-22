# The algorithm Extended JSHuntingYard in detail



    private List<ExpressionElement> infixToRPN(String[] inputTokens) {
	ArrayList<ExpressionElement> out = new ArrayList<ExpressionElement>();
	Stack<ExpressionElement> stack = new Stack<ExpressionElement>();
		// For all the input tokens read the next token
		for (int tokenIndex = 0; tokenIndex<inputTokens.length;tokenIndex++) {
			String token = inputTokens[tokenIndex];
			if (isOperator(token)) {
			 Function operator = operators.get(token);
			 if (operator.isUserFunction()) {
			  tokenIndex = new UserFunctionParser(out).parse(inputTokens,tokenIndex);
			  out.add(operator);
			  continue;
			 }
			 // If token is an operator (x) 
			 while (!stack.empty() && isOperator(stack.peek())) {
				if ((isAssociative(operator, Associativity.LEFT) 
					&& cmpPrecedence(operator, stack.peek()) <= 0)
					|| (isAssociative(operator, Associativity.RIGHT) 
					&& cmpPrecedence(operator, stack.peek()) < 0)) {
				out.add(stack.pop()); 	
				continue;
				}
				break;
			}
			stack.push(operator);
			} else if (token.equals("(")) {
			   stack.push(new LeftParenthese()); 	
			} else if (token.equals(")")) {
			while (!stack.empty() && !(stack.peek() instanceof LeftParenthese)) {
				out.add(stack.pop()); 
			}
			stack.pop(); 
			} else if (!token.isEmpty()){
			  out.add(FunctionArgumentFactory.createObject(token)); 
			}
			}
			while (!stack.empty()) {
				out.add(stack.pop());
			}
			return out;
    }

The running time complexity of this algorithm, one has only to note that each token will be read once, each number, function, or operator will be printed once, and each function, operator, or parenthesis will be pushed onto the stack and popped off the stack once – therefore, there are at most a constant number of operations executed per token, and the running time is thus O(n) – linear in the size of the input.

The shunting yard algorithm can also be applied to produce prefix notation (also known as polish notation). To do this one would simply start from the end of a string of tokens to be parsed and work backwards, reverse the output queue (therefore making the output queue an output stack), and flip the left and right parenthesis behavior (remembering that the now-left parenthesis behavior should pop until it finds a now-right parenthesis).