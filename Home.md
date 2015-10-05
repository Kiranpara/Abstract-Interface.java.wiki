## Abstract in java?
 An abstract class is class that is declared using the abstract keyword.An abstract class cannot be instantiated.It can be used only as a super-class for those classes that extend the abstract class.The default functionality of the class still exists,with its fields,methods and constructors being accessed in the same way as with the other classes.
   Moreover,an abstract class may contain methods without any implementation,called abstract methods.The declaration of abstract method.The declaration of an abstract method starts with the abstract keyword and ends with a semicolon, instead of the method’s body.

## Syntax :

abstract class class_name { }

Abstract method Syntax :

abstract return_type function_name (); // No definition

Example of Abstract class

                abstract class A

## What is an interface?
    Interface looks like class but it is not a class. An interface can have methods and variables just like the class but the methods declared in interface are by default abstract (only method signature, no body). Also, the variables declared in an interface are public, static & final by default. We will discuss these points in detail later in this post.

## What is the use of interfaces:
       As stated above they are used for abstraction. Since methods in interfaces does not have body, they have to be implemented by the class before you can access them. The class that implements interface must implement all the methods of that interface. Also, java programming language does not support multiple inheritance, using interfaces we can achieve this as a class can implement more than one interfaces, however it cannot extend more than one classes.

## Declaration:
Interfaces are declared by specifying a keyword “interface”. E.g.:

interface MyInterface
{
   /* All the methods are public abstract by default
    * Note down that these methods are not having body
    */
   public void method1();
   public void method2();
}
Interface Implementation## 

This is how a class implements an interface. It has to provide thebody of all the methods that are declared in interface.
Note: Class implements interface but an interface extends another interface.

interface MyInterface
{
   public void method1();
   public void method2();
}
class XYZ implements MyInterface
{
  public void method1()
  {
      System.out.println("implementation of method1");
  }
  public void method2()
  {
      System.out.println("implementation of method2");
  }
  public static void main(String arg[])
  {
      MyInterface obj = new XYZ();
      obj. method1();
  }
}



