# Packages, Strings and Information Hiding

Java API:

	- Is a library of ~4240 classes (Java 8), developed by experts
	- Is part of both JDK and JRE
	- Contain many packages (e.g. java.util, java.io etc.)
	- java.lang -> contains fundamental classes e.g. String class
	- java.util -> contains Data Structure classes
	- java.io   -> contains Reading & Writing classes 
	- java.net  -> contains Networking classes (e.g. downloading a web page)
	- java.sql  -> contains Database classes (retreiveing/restoring data in databases)
	
	- Good API's help you write new logic without 're-inventing the wheel'
	- Good API's improve their performance in newer versions of the API
	- Good API's also gain new functionality in newer versions 
	
Packages: 

	- using full package name (e.g. java.util.Date) is better than using java.util.*. This is so importing two 
	  packages which have a common class name doesn't confuse your application
	  e.g. import java.util.Date
	       import java.sql.Date
		   
	       Date date = new Date();  --> it's not clear which package Date is being used from 
	- java.util* -> imports all classes from util directory, and no lower directory. To import classes from 
	  java.util.concurrent, it would have to be specified explicity 
	- packages should be named using lowercase alphanets, rarely use digits, generally less than 8 characters
	
Strings:

	- Strings can be defined using the following:
		1) String s = new String();
		2) String s = new String("hello!");
		3) char[] cArray = {'h', 'e', 'l', 'l', 'o', '!'};
		   String s = new String(cArray);
		4) String s = "hello!"	// this is recommended since it creates a String object in the most efficient way
		
	- String class uses a char array to store text
	  Java uses UTF-16 for representing characters (an implementation of Unicode character set)
	  A String in java is therefore a sequence of unicode characters
	  String is immutable
	  
	  **A String object is therefore an immutable sequence of unicode characters**
	  
	- Strings can be directly assigned literals. This is also true of wrapper classes  
	  e.g: String s = "hello";
	       Integer i = 42;
	
	- All Strings created using String literals are stored in a special area of memory called 'String pool'. String 
	  pool saves memory by re-using String literals when needing a duplicate, instead of creating another one.
			
	  e.g. String s = "hello"; String y = "hello". 
		   the String pool assigns the same String literal, 'hello', to both s and y instead of creating a new literal
		   for each one.
	  
	  This does not work for Strings created using 'new' keyword - they would create 2 seperate objects for the same
	  String text
	  
String Class:

	- Allows to perform compare, search, examine individual characters, extract substrings, case translation, replace, split 
	- compareTo: - returns 0 if both strings are identical
		     - returns an integer value after comparing unicode characters between both strings. Returns a +ve
				   integer if the the String object follows the argument String (e.g. if String object is in capitals)
				   returns -ve integer if String object lexicographically precedes argument String
	- valueOf: returns a String represenation of the argument, e.g: String.valueOf(1.3), returns "1.3" as a String object
	           (N.B. this is a static method, so can be called directly)
			   
	- 3rd party String tools: Apache Commons Lang ~ StringUtils
				  Guava's String Utility Classes
							  
String Pool: 

	- Strings created using String literal (e.g. String s = "helllo") are stored in the string pool on the Heap
	- Literals with same content share storage
	- Strings created using 'new' are the same as ordinary objects, and have no storage sharing 
	
![string pool image](https://i.imgur.com/rfJGzpL.jpg)

	- Creating a String object using the 'new' keyword creates a String object in the Heap that acts as a reference
	  to the actual String object within the String pool.
	  e.g: String str = new String("Hello World");
	  
		   if 'Hello World' does not already exist in the String pool, then the above line would create 2 String
		   objects; one within the Heap (outside String pool) to which 'str' refers to, and one wihtin the String pool
		   that has the value 'Hello World', to which the String object outside String pool refers to. 
		   
		   if the line was run again, a new object would be created in the Heap (outside String pool) which also 
		   refers to the String object within the Heap 
	
	- String pool therefore saves memory by only having one object for each reference that requires the same value
	
	- There is only one copy of the String pool within the Heap, and is also called String table
	- **intern**: a string pool element
	- **String interning**: process of building string pool
	
String Interning by JVM:
	
	1) Create new String object with given literal (e.g. String str = new String ("Hello World");)
	   (this creates 2 String objects as mentioned above; one inside the string pool, and one outside)
	2) Invoke intern() method:
`	   if (String in string pool)`
		`return existing reference`
	   `else`
		`add to string pool and return reference`
	
		The string variable on the stack therefore points directly to the Stirng object in string pool. The String 
		object created in the Heap is abandoned and would be garbage collected later
		
	- intern() method essentially just adds the string value to string pool if it doesn't exist already, and 
	  discards the 'middle-man' string object in the Heap, so there is a direct reference to the String object in
	  the string pool
	  
	- Interning in practise:
	
		  String s1 = "hello!"; 
		  String s5 = "lo!";
		  
		  System.out.println("s1 == \"hel\" + s5: " + (s1 == "hel" + s5));
	
		  // Since s5 is a variable, it doesn't get evaluated until runtime. It would therefore not
		  // be considered as a literal. This can be fixed if s5 is made final, therefore forcing it to
		  // be evaluated at compile-time 