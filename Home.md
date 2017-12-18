# Java in-depth Course wiki!

------------------------------------------ SECTION 2 - WHAT IS JAVA -------------------------------------------

Java is:

	- General Purpose: is not constricted to one particular domain
	- Object-orientated: allows model real world scenarios in a more natural way
	- Platform Indepenent: WORA(write once run anywhere, regardless of platform or architecture)
	- Concurret: allows programs to perform multiple tasks at once
	- Very fast: almost indistinguishabe from C or C++
	
	
	- Familiar syntax: to C and C++ since these were popular when Java was invented in mid-90s
	- Simple and Safe: easy to use unlike C & C++ (e.g. no complex memory management)
	- Secure: should not cause harm to platform it runs on 
	
	- Has extensive libraries (APIs) to allow new logic to be written

	- Before Java, HTML sites were static. Through Java applets, dynamic web applications could be created.
	- Was initially designed to work in a networked environment 
	
Compilation:

	- Computers understand instructions in terms of 0 and 1 sequences (machine language/ machine code)
	- Assembly Langauge: provides higher-level notations for writing instructions.
	  The Assembler translates Assembly language into machine language (since computers only understand machine code) 
	  
	  Assembly language -> assembler -> machine language
	
	- High-level languages hide the low-level details of low-level languages  
	  Are easier to read and write
	- High-level languages need to be translated to machine code (or another language). This is done through a compiler. 
	  
	  Source code -> compiler -> target language
	  
	  Not all languages are compiled into machine code.
	  e.g Java is compiled into BYTECODE
	  
	  
	 - A typical compiler outputs code through the following sequence:
	 
	  Source code -> compiler -> machine code -> CPU -> results
	


Core compilation Operations:

	- Verifying syntax and semantics of source code: rules of programming language are adhered to
	- Code optimisation (for faster execution)
	- Generate machine code
	
Platform Dependency: means programs can only run on the platform they are specifically built for.

	
	
CPU's fetch-and-execute Cycle:

	1) When a program is started, it gets loaded into memory as machine code
	2) the CPU fetches an instruction (i.e. part of the program) from memory and executes it. The CPU also
	   fetches any other data it needs to process the information 
	3) Any data returned by executing the instruction is returned back to the memory
	4) the CPU then fetches the next instruction to execute
	5) cycle continues until all instructions are executed
	
Interpreter: 

	- is a program that directly executes source code 
		
		source code -> interpreter -> results
	
	- the interpreter is a program, so the CPU needs to execute the interpreter, which then executes the source code
	- interpreters are just virtual machines which simulate a CPU
	
	
	- Intepreter's Fetch-and-execute cycle:
		1) interpreter fetches instruction from memory, however the instruction is a statement within source code
		2) understands what is necessary to carry out the statement
		   [ ABOVE 2 STEPS ARE DONE BY A COMPILER ]
		3) executes a pre-compiled machine code from its library that matches the statement from memory 
		   (it is therefore not compiling its own machine code) 

	- Due to the way an interpreter executes source code, it acheives platform independence. The only requirement
	  is to install an interpreter specific to the platform
	  
	  When converting source code into machine code, we cannot achieve platform independence since the machine 
	  code is specific to the platform. 
	  
	  
	Advantages:
		- Platform independence
		- no compilation step. Program execution can start immediately
		- Easier to update. 
	
	Disadvantages:
		- much slower execution than compiled code (costly memory access, requires re-interpretation each time 
		  program is run)
		- The interpreter needs to be loaded into memory along with the source code, taking up more memory


How Java achieves platform independence without affecting execution speed:	

	 - Typically, compilation allows for fast execution, but no platform independence
			      interpretation has slow execution, but allows for platform independence
			   
	 - Java uses both interpretation and compilation to enjoy fast execution AND platform independence
		
			source code -> Java compiler -> Java byte code -> JVM -> results
		
		e.g: 1) java program called Hello.java is run
	             2) Hello.java is compiled using compiler (javac) into Hello.class which is in bytecode
		     3) Hello.class is then fed into a platform-specific JVM to be interpreted for that platform
				The JVM interpreting bytecode is much faster than interpreting source code since:
					- it doesn't have to worry about syntax/rules/symantics
					- bytecode is compact (which is also beneficial when transferring quickly across networks)
					- bytecode is optimised
		     4) Program is executed
			 
			 
Java Virtual Machine:

	- Can be used for other languages, turning them into bytecode and giving them platform independence
	- JVM allows Java acheve security, platform independence and fast execution 
	- Normal computers use machine code for executing an instruction set, while JVM uses bytecode to execute
	  an instruction set.
	- Manipulates memory at runtime (when program is actually executed)
	
	Responsibilities:

		- Loading and interpreting bytecode
		- Security (since java was developed for a networked environment and java programs can be downloaded from
				    across a network. Ensures nothing harmful is contained)
		- Automatic memory management, unlike C/C++
		
	
	Three Important Points about JVM:
		1) JVM Specification: - a document that describes JVM's features and how it should work. Also specifies the
							   bytcode instruction set.
							 - Anyone can therefore create their own JVM using the specification
							 - (there is also a Java Language Specification, JLS, which details language syntax and
								symantics of the Java language)
		
		2) A concrete implementation of the JVM specification (e.g. Oracle's HotSpot JVM and IBM's JVM)
		
		3) Runtime instance: an instance of a concrete JVM implementation. Therefore every time a program is 
							executed, an instance of the entire JVM program is loaded into memory.
							JVM then loads the java program (e.g. Hello.class) into memory too and executes it.
							
						   - Each java application therefore runs inside a concrete implementation of the JVM.
						   - A runtime instance only runs one application
	
	
There are 3 platforms used to develop java applications on different devices:
	
	Java SE (previously called J2SE):
		- Used for developing standalone applications that run on desktops and servers 
		
	Java EE (previously called J2EE):
		- used for developing enterprise applications for servers (e.g. e-commerce Websites) 
		- Uses Servlets, JSP pages etc.
		- Also includes Java SE and other libraries specific to developing enterprise applications 
		
	Java Micro Edition (previously called J2ME):
		- used for developing applications for resource-constrained devices, e.g. phones
	

Java SE comes in 2 versions:
	- Java Runtime Environment (JRE): - only runs Java programs, and is used to run Java applications
									  - Comes with JVM and Java API (standard Java libraries) 
									  
	- Java Development Kit (JDK): - used to run AND develop Java programs
								  - Comes with JRE (JVM & Java API) and Devkelopment Tools (e.g. compiler)

IDE - integrated development environment

JDK has 2 JRE's: - public JRE, used when running web applications 
				 - private JRE, used by the JDK
				 
Java Program Structure:
	Class	
		Variable declarations	
		Constructors
		Methods
		Nested Classes
		
		
-------------------------- SECTION 3 --------------------------------------

OOP - invented in 1960's to implement large projects in a simple way 
	- Models real-world scenarios in a more natural way
	
	
Class: - 'state' of objects is defined by variables
	   - 'behaviour' of objects is definde by methods
	   
	   - both variables and methods within a class are considered 'members'
	   
	   can also have:
	   - member classes (are nested classes) 
	   - member interfaces
	   
	   
Variables: - can either hold raw data (primitive types), or Object references
		   - Instance variables: - declared at class-level, and represent object's state
								 - are initialised with a default value if not specified
								 - cannot be re-initialised at class-level
		   - Local variables: - do not get default values if not specified. Must be 
								initialised before using, other generates compilation errors 

Java is a Statically typed language, meaning if a variable of one type is assigned a
value of another type, there will be compilation errors (is called Static type checking).

Dynamically type language - a language which doesn't check variable types 

