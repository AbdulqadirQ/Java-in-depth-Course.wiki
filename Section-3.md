# Classes, Objects, and their Members

OOP 

    - invented in 1960's to implement large projects in a simple way 
    - Models real-world scenarios in a more natural way
	
	
Class: 

       - 'state' of objects is defined by variables
       - 'behaviour' of objects is definde by methods
	   
	   - both variables and methods within a class are considered 'members'
	   
	   can also have:
	   - member classes (are nested classes) 
	   - member interfaces
	   
	   
Variables: 
 
- can either hold raw data (primitive types), or Object references
- Instance variables: - declared at class-level, and represent object's state
- are initialised with a default value if not specified
- cannot be re-initialised at class-level
- Local variables: - do not get default values if not specified. Must be initialised before using, other generates compilation errors 

Java is a Statically typed language, meaning if a variable of one type is assigned a
value of another type, there will be compilation errors (is called Static type checking).

Dynamically type language - a language which doesn't check variable types 


Signed two's complement: [link to extra resource](https://www.cs.cornell.edu/~tomf/notes/cps104/twoscomp.html)

	- is a way most computers represent integers, and how Java represents integers too 
	- Postive numbers are represented using normal binary, e.g. 28 is represented by 00011100
	- Negative numbers are represented by inversing the binary digits in the positive version, and then adding one:
	  e.g: -28 is represented by inverting 28, so 11100011, and then adding one
											   so 11100100
		
	  e.g2: 4 -> 8 bit binary -> 00000100
		   -4 -> 8 bit binary -> 11111100

Integer Literal Formats:
	
	- byte b = 100;
	- short s = 1000;
	- int i = -10000;
	- long l = 1000000L; // L is required if value is above int range
	
	- int y = 0x41; // hexadecimal, y=65 (4*16^2 + 1*16^0). Literal starts with '0x' to show it's hexadecimal
	- int y = 0b01000001; // binary, y = 65 (1*2^6 + 1*2^0). Literal starts wtih '0b' to show it's decimal
	- int y = 0101; // octal, y=65, (1*8^2 + 1*8^0). Literal starts with '0' to show it's octal
	
	
Floating-point Numbers:

	- double is 64-bit, while float is 32-bit. This means double is more precise, however there are an infinite
	  number of real numbers between even a small range, e.g. 1.1 and 1.2.
	  Floating-point numbers therefore cannot be accurately represented by either float or double (which have a 
	  fixed number of bits). Many values are approximated
	  
	- float and double should be avoided for monetary calculations. BigDecimal should be used instead.
	  int or long can also be used as long as the decimal point is kept track of
	 
	
char:

	- char is a numeric primitive type  
	- char is represented by 16-bit unsigned integer (can only have positve values)
	- char c = 'A'; and char c = 65; would both have the same effect (since in Unicode, 65 -> A) 
	 
Boolean:

	- bit-depth of boolean types is JVM specific (therefore differs between platforms)
	

Type Casting:

	- Only numeric-to-numeric casting is possible (therefore for all primitive types except boolean)
	- 2 types of casting:
		- Implicit: smaller to larger (is referred to as widening conversion, since range of data type is being increased)
					e.g. int x = 65;
						 long y = x; 
						 
						 y is implicitly casted by the compiler to have a larger bit depth (64-bit instead of 32-bit)
		- Explicit: Larger tp smaller (is referred to as narrowing conversion, since range of data type is being decreased)			 
					e.g. long y = 42;
						 int x = (int)y:
						 

Information loss in Explicit Casting:

	- Out-of-range assignments, e.g. byte y = (byte) 123456; -> y is assigned the value 64, since that's the 
	  largest value a byte can fit. The rest is discarded 
	- Truncation: Floating-point to integer/char will always truncate. e.g. int y = (int) 0.9; -> y becomes 0.

Object References:

e.g: Student s = new Student();

There are 3 parts to this statement:

	- 'Student s': tells JVM to allocate space in memory for a reference variable
	- 'new Student()': tells JVM to allocate space for a new Student object in memory
	- '=': is the assignment operator, which assigns the memory address of Student object to variable 's'
	
	
Data Structure - an organised collection of related data 

Arrays:

	- in Java, arrays are objects, and are stored on the Heap like other objects
	- 3 ways to initialise an array:
		- int[] arr = new int[7];
		- int[] arr = new int[]{9,11,2,5,4,4,6};
		- int[] arr = {9,11,2,5,4,4,6};
	- Arrays use a linear layout, so all elements are stored next to each other. Accessing element 5 would take the
	  exact same time as accessing element 1000 -> fast random access, O(1)
	  However if we want to search the array for a particular element, it can be slow since we have to search every
	  element of the array -> linear time, O(n) 
	  Other data structures exists that allow faster search
	 
	- 2D arrays is just a 1D array object in the Heap, each cell of which points to another array in the Heap
	  e.g: int[][] myArray = new int[4][2];
		   
          JVM creates a 1D array of size 4. Each cell of the 1D array then references a new 1D array of size 2.
		   
![2D array creation](https://i.imgur.com/Yd5MJh6.jpg)
		   
	- Initialise 2D array: int[][] myArray = new int[][]{{9,11},{2,5},{4,4},{6,13}};
	- using .length() method on a 2D array would return the number of rows (since it gets the length of the 
	  array which holds the other arrays)

Array with Irregular Rows:

	- Since a 2D array is just an array of arrays, we can specify a certain number of rows for each column
	- e.g: int[][] myArray = new int[2][];
		   myArray[0] = new int[5];
		   myArray[1] = new int[2];
		   
		   // so column 1 of myArray contains an array of size 6
		   // column 2 of myArray contains an array of size 3
	- This allows for an array to not be mirrored (creates a non-symmmetrical, triangular array)
![2D irregular array](https://i.imgur.com/uQZNs88.jpg) 

Methods:

	- define behaviour
	- method 'parameters', when defining a method. method 'arguments' when invoking a method.
	- a method can return a different type than defined in its definition, but only if the return value is 
	  smaller. 
	  
	  e.g: int getId(){
			   byte x = 5;
			   return x
		   }
		   
		   // this is valud since byte is smaller than int, therefore is compatible with the method's return type
	
	- static methods are class-level methods that don't have access to instance variables or methods. They can 
	  only access static variables 
	  
	- when primitives are passed during method invocation, their value wouldn't change since only a copy of the 
	  value has been created in the Stack for that method.
	  when an object reference is passed during method invocation, its value can change since the stack only 
	  copies a reference to the object within the heap, and does not duplicate the object itself. Even though 
	  the variable is called something else within a method, it would still point to the same memory location 
	  within the Heap as the reference during method invocation points to. 
	  
	  Java is therefore 'Pass by Value'
	  

Method Overloading:

	- multiple versions of the same method name, in the same class, but with different parameters
	- changing only the return type of a method when trying to overload would give a compiler error
	- only making a method static to overload would also give a compiler error 
	
	- invoking overloaded methods with similar data types would result in the most specific being called.
	  e.g. void methodTest(short s) and void methodTest(int i). 
	       if byte b = 22; was used to invoke, i.e. methodTest(b);
	       then method with parameter 'short' would be used instead of 'int', since that's the most specific
		   
Varags:

	- e.g: foo(boolean flag, int...items)
		   // this method can take zero to infinite number of int arguments 
	- varargs parameter must be the last parameter defined within the method
	- printf method within java library uses varargs to allow multiple strings to be formatted
	- An array can be passed as an argument when invoking a method that has a varargs parameter, since the parameter
	  is just an array