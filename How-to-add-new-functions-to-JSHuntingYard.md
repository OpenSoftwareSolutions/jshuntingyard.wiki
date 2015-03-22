# Function

Lets say you wan't to add the function "substr" to the implementation.
The function "substr" will cut an existing string based on a begin and an end index.

1. Create a class which extends AbstractOperator
2. In the constructor you need to specify the name of the function "substr", the number of parameters, the associativity and the precedence (what kind of function).
3. Two methods (`isUserFunction()` and `execute(FunctionArgument<?>... args)` must be overwritten
4. In the last step the new class has to be added to the class `ExtendedHuntingYardParser`.

## Here the class `Substring()`

    public class Substring extends AbstractOperator {

	public Substring() {
		super("substr", 3, Associativity.LEFT, Precedence.USERFUNCTION);
	}

	@Override
	public boolean isUserFunction() {
		return true;
	}

	@Override
	public FunctionArgument<?> execute(FunctionArgument<?>... args)
			throws IllegalArgumentException {
		assertNumArgs(args);
		String string = (String) args[0].getValue();
		Integer begin = (Integer) args[1].getValue();
		Integer end = (Integer) args[2].getValue();

		return FunctionArgumentFactory.createString(string.substring(begin, end));
	}
    }

## Here where to add the class `Substring()` in the class `ExtendedHuntingYardParser`

    public ExtendedHuntingYardParser() {
	operators = new HashMap<String, Function>();
	addFunction(new Add());
	addFunction(new Subtract());
	addFunction(new Multiply());
	addFunction(new Divide());
        ...
	addFunction(new Substring());
    }