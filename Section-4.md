# Operators and Control-flow Statements

Ternary operator: 

e.g. (x > 3) ? x : 0
if x is greater than 3, return x, else return 0
							
e.g2. greeting = "Hello " + (user.isMale()? "Mr." : "Ms.") + user.name();
				  
data types can be promoted to larger data types during operations. E.g. int x = long y * int z 																		      
                                                                   x would be promoted into a long 

Comparing 2 objects using '==' or '!=' would be comparing the memory location of the objects, and not the value of the objects themselves. Instead we usually compare objects to 'null' to check if a reference exists, e.g:
		
    boolean foo(Student s){		
        if(s == null){
	    return false;
        }
    }
	
&& operator: if left operand is false, the entire statement is false (without even checking right operand)
  || operator: if left operand is true, the entire statement is true (without even checking right operand)
  
  These can therefore potentially imporove performance by reducing the number of tests needed to be done.
  It can also be use to execute error-free code
  
  e.g:
  
  if (s != null && s.getGender() == "male"){
  }
  
  this if statement first checks for a NullPointerException for the object before accessing the get method 
	  
	  
Precedence rules: HIGHER	! -> && -> ||	LOWER 
	
Bitwise Operators:

	- operate on individual bits of operands . These are used in embedded systems where there are extreme memory 
	  constraints. Also used in compression and encryption i.e. in very low-level programming work where 
	  performance is key 
						  
	- 4 types of Bitwise operators:
		1) & [Bitwise AND]. Returns 1 if both input bits are 1 
		
			e.g: x = 1, y = 3. (x & y) would return 1
			
				 since: 00000000 00000000 00000000 00000001 (x)
						00000000 00000000 00000000 00000011 (y)
						-----------------------------------
						00000000 00000000 00000000 00000001		-> this is the output, i.e. 1. Since 2nd column is
																    0 and 1, therefore returns 0.
																	
		2) | [Bitwise OR]. Returns 1 if either input bits is 1
		
						e.g: x = 1, y = 3. (x | y) would return 3
			
				 since: 00000000 00000000 00000000 00000001 (x)
						00000000 00000000 00000000 00000011 (y)
						-----------------------------------
						00000000 00000000 00000000 00000011		-> this is the output, i.e. 3. Since 2nd column is
																    0 and 1, therefore returns 1.	
		
				
		3) ^ [Bitwise XOR]. Returns 1 if only ONE input bit is 1 
		
			e.g: x = 1, y = 3. (x ^ y) would return 2
			
				 since: 00000000 00000000 00000000 00000001 (x)
						00000000 00000000 00000000 00000011 (y)
						-----------------------------------
						00000000 00000000 00000000 00000010		-> this is the output, i.e. 1. Since 1st column is
																    1 and 1, therefore returns 0.	
		
		4) ~ [Bitwise NOT]. Is a unary operator. It also inverts bits 
		
			e.g: x = 1. ~x would return -2
			
				since: ~(00000000 00000000 00000000 00000001) 
					  =  11111111 11111111 11111111 11111110	-> this is the output, i.e. -2, since using two's
																    complement turns this binary value into -2 
		
		
		- & and | operators check operands on either side before returning a true/false, unlike the short-circuit
		operators && and || 
		
		- bitwise operators only work on integer types
		
Bit Shift operators: shift bits

	- Left-shift Operator: Left shifts left operand by # of bits specified on the right
		e.g. 6 can be represented as: 00000000 00000000 00000000 00000110
							 6 << 1 = 00000000 00000000 00000000 00001100  -> result is 12 
	  
	  Left-shifting by 1 is the same as multiplying by 2  
								 
	- Unsigned Right-shift Operator: Right shifts left operand by # of bits specified on the right
	    e.g. 6 can be represented as: 00000000 00000000 00000000 00000110
		       				6 >>> 1 = 00000000 00000000 00000000 00000011  -> result is 3 
							 
	  Unsigned right-shifting by 1 is the same as dividing by 2

	- Signed Right-shift Operator: is the same as Unsigned Right Shift except sign is preserved
	    e.g. -2,147,483,552 can be represented as: 10000000 00000000 00000000 01100000
		       				 -2,147,483,552 >> 4 = 11111000 00000000 00000000 00000110  -> result is -134,217,722 
							 
							The number therefore still stays negaive (two's complement) while also being right-shifted
	
	- Applications:
		- Can be used within compiler optimisation to replace multiplication and division, providing faster compilation
		- used within hash tables and hash maps
		- used heavily within embedded and games programming
		- used within systems with no floating-point support in hardware 
		  (https://stackoverflow.com/questions/520625/have-you-ever-had-to-use-bit-shifting-in-real-projects?rq=1)
	
When to use a switch statement over if:

	- if it improves readability (e.g. having lots of if(num==0), else if(num==1)... code blocks)
	- intent: if we want to limit code from other developers. Since a switch statement can have much less logic 
			  an if statement, by using switch statement other developers would know an if statement, and therefore,
			  extra logic is deliberately not needed here 
	- Speed: switch has O(1) speed, while an if statement has O(N) speed (since it needs to go through all statements)
	
For-loops:

		- infinite for-loop e.g:
			for(;;){
				if(getTime() == 8){
					sendEmails();
				}
			}
			
		- parallel iteration e.g:	
			int[] iArray = {1,2,3};
			int[] jArray = {4,5,6};
			for(int i = 0, j = 0; i < iArray.length && j < jArray.length; i++, j++){
				System.out.println(iArray[i] + " " + jArray[j]);
			}
			
		- Traditional for-loops should be preferred over for-each loops when needing to know the index of arrays,
		  parralel iteration, and backwards iteration
		  
Break:

	int num = 0;
	
	outermost: for(int i = 0; i < 10; i++) {
		for(int j = 0; j < 10; j++) {
			if(i == 5 && j ==5) {
				break outermost;
			}
			num++;
		}
	}
	System.out.println("num: " + num);	
	
	// normally only the inner for-loop would break, however here the 'outermost' for-loop is broken 
	// when the if test passes (since the break has been labelled)
	// would print out 55 in this case
	
Continue:

	int num = 0;
	
	outermost: for(int i = 0; i < 10; i++) {
		for(int j = 0; j < 10; j++) {
			if(i == 5 && j ==5) {
				continue outermost;
			}
			num++;
		}
	}
	System.out.println("num: " + num);
	
	// noramlly a continue statement skips to the next iteration in the loop once. In this case, using a labelled
	// continue statement skips the outer for-loop's current iteration. Therefore, while i = 5 and j = 5, the 
	// outer for-loop skips straight to i = 6 iteration.
	// This misses out the 5 remaining iterations of the inner for-loop, so in the end num = 95.