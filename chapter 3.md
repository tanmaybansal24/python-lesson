1. **Stored (and reused) Steps**
   Program:                    Output  
   def thing():                Hello
    print('Hello')             Fun
    print('Fun')               Zip
   thing()                     Hello
   print('Zip')                Fun
   thing()
2. **Python Functions**
    • There are two kinds of functions in Python.
    - Built-in functions that are provided as part of Python - print(),
    input(), type(), float(), int() ...
    - Functions that we define ourselves and then use
    • We treat function names as “new” reserved words
    (i.e., we avoid them as variable names)
3. **Function Definition**
    • In Python a function is some reusable code that takes arguments(s) as input, does some computation, and then returns a result or results
    • We define a function using the def reserved word
    • We call/invoke the function by using the function name parentheses, and arguments in an expression
4. **Max Function** - A function is some stored code that we use. A
function takes some input and produces an output.            >>> big = max('Hello world')                                          >>> print(big)
5. **String Conversions**
    • You can also use int() and float() to convert between strings and integers
    • You will get an error if the string does not contain numeric characters
6. **Functions of Our Own…**
      Building our Own Functions
    • We create a new function using the def keyword followed by
    optional parameters in parentheses
    • We indent the body of the function
    • This defines the function but does not execute the body of the function
7. **Definitions and Uses**
    • Once we have defined a function, we can call (or invoke) it
    as many times as we like
    • This is the store and reuse pattern
    x = 5
    print('Hello')
    def print_lyrics():
    print("I'm a lumberjack, and I'm okay.")
    print('I sleep all night and I work all day.')
    print('Yo')
    print_lyrics()
    x = x + 2
    print(x)
8. **Arguments**- 
        An argument is a value we pass into the function as its input when we call the function
    • We use arguments so we can direct the function to do different kinds of work when we call it at different times
    • We put the arguments in parentheses after the name of the function
9. **Parameters**
        A parameter is a variable which we use in the function definition. It is a “handle” that allows the code in the function to access the arguments for a particular function invocation.

        >>> def greet(lang):
            if lang == 'es':
            print('Hola')
            elif lang == 'fr':
            print('Bonjour')
            else:
            print('Hello')
        >>> greet('en')
            Hello
        >>> greet('es')
            Hola
        >>> greet('fr')
            Bonjour
10. **Return Values**
        Often a function will take its arguments, do some computation, and return a value to be used as the value of the function call in the calling expression. The return keyword is used for this.

        • A “fruitful” function is one that produces a result (or return value)
        • The return statement ends the function execution and“sends back” the result of the function

    def greet():
      return "Hello"
    print(greet(), "Glenn")
    print(greet(), "Sally")
11. **Arguments, Parameters, and Results**
    def max(inp):
    blah
    blah
    for x in inp:
    blah
    blah
    return 'w'
12. **Multiple Parameters / Arguments**
    • We can define more than one parameter in the function definition
    • We simply add more arguments when we call the function
    • We match the number and order of arguments and parameters

    def addtwo(a, b):
    added = a + b
    return added
    x = addtwo(3, 5)
    print(x)
    8
13. **Void (non-fruitful) Functions**
    • When a function does not return a value, we call it a “void function
    • Functions that return values are “fruitful” functions
    • Void functions are “not fruitful
14. **To function or not to function...**
    • Organize your code into “paragraphs” - capture a complete
thought and “name it”
    • Don’t repeat yourself - make it work once and then reuse it
    • If something gets too long or complex, break it up into logical chunks and put those chunks in functions
    • Make a library of common stuff that you do over and over -perhaps share this with your friends...