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