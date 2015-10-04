## Q.WHAT IS JAVA .UTIL?

Package java .util contains the collection of frame works,legacy collection of classes,event,date ,time facilities,internationalization and miscellaneous utility classes.

## SOME CLASSES OF JAVA.UTIL:

1: Java .util array

2: Java .util currency

3: java .util date

4: java .util calendar

5: java .util local

6: java .util scanner

7: java .util eventobject

8: java .util stake

9: java .util timer

10: java .util timertask

11: java .util vector

# method use in scanner

## METHOD DESCRIPTION

1. nextbyte()

2. nextshort()

3. nextint()

4. nextlong()

5. next()

6. nextline()

7. nextboolean()

8. nextfloat()

9. nextdouble()

## SCANNER CLASSE.

we import the scanner class. 
the import statement should be the first line in our program.and then as usual we write the code for our class or program ,similar to what we have done earlier.

import.java.util.scanner;

public class prime{

publi static void main(string[]args) {

### example:
the following code shows the complete program which show that three number take from user and then take sum of these three number:

import java .util.scanner;

public class addition{

public static void main (string[] args){

scanner m= new scanner(system.in);

system.out.print("enter first number:");

int firstnumber=m.nextint();

system.out.print("enter second number:");

int secondnumber=m.nextint();

system.out.print("enter third number:");

int thirdnumber=m.nextint();

int sum = firstNumber + secondNumber+thirdnumber;

System.out.println(”The result of addition was " + sum);
}
}
}
## Other Pakages that use util.java are:-2 java.applet:

### 1:java.applet:

provides the classes that ar necessary to create an applet and the classes use applet to communicate with its applet context.

### 2:java.awt:

It contains all of the classes for creating user interfaces and for painting graphics and images.

### 3:java.net:

it provides all of the classes that are implementaing for networking application.
### 4: java.sql:

It provides the API for accessing and processing data stored in a data source (Relational database) using the Java programming language.

### 5: java.security 
It provides the classes and interfaces for the security frameworks.

### 6: java.text:
It provides classes and interfaces for handling text, date, time and messaging.

### 7:java.math:
It provides classes for mathematical operations i.e BigDecimal and BigInteger.

### 8:: java.lang:
It provides classes that are fundamentals to the design of the java programming language.

### 9: java.io:
It provides for system input and output through data streams, serialization and file system.


## Garbage Collector:-

The garbage collector is a program which runs on the Java virtual Machine which get rid of objects which are not being used by a Java application anymore. It is a form of automatic management.

The garbage collecter looks for objects which are not being used any more and get rid of them, freeing up the memory so other new objets can use that piece of memory.

Automatic memory schema like garbage collection makes it so that programmer does not have to worry so much about memory management issues, so he or she can focus more on developing the application they need to develop.