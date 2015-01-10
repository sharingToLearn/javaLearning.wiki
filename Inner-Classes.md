INNER CLASS
Definition:
Java inner class or nested class(Static Nested Class) is a class i.e. declared inside the class or interface.
We use inner classes to logically group classes and interfaces in one place so that it can be more readable and maintainable.
Difference between nested class and inner class in Java:
Inner class is a part of nested class. Non-static nested classes are known as inner classes. 

Types of Nested classes
There are two types of nested classes non-static and static nested classes.The non-static nested classes are also known as inner classes. 
1.	non-static nested class(inner class) 
o	a)Member inner class
o	b)Anonymous inner class
o	c)Local inner class
2.	static nested class


1)	Member inner class
A class that is declared inside a class but outside a method is known as member inner class.
Invocation of Member Inner class
1.	From within the class
2.	From outside the class
Example of member inner class that is invoked inside a class
In this example, we are invoking the method of member inner class from the display method of Outer class.

         class TestMemberOuter1{  
	       private int data=30;  
	       class Inner{  
	       void msg(){System.out.println("data is "+data);}  
	                  }  	   
	        void display(){  
	            Inner in=new Inner();  
	            in.msg();  
	                   }  
	      public static void main(String args[]){  
	      TestMemberOuter1 obj=new TestMemberOuter1();  
	      obj.display();  
	 }  
	}

Example of member inner class that is invoked outside a class
In this example, we are invoking the msg() method of Inner class from outside the outer class i.e. Test class. 
	<b><i>//Program of member inner class that is invoked outside a class</i></b>  
	 
 
	class Outer{  
	  private int data=30;  
	  class Inner{  
	   void msg(){System.out.println("data is"+data);}  
	  }  
	}  	  
	class TestMemberInner{  
	 public static void main(String args[]){  
	  Outer obj=new Outer();  
	  Outer.Inner in=obj.new Inner();  
	  in.msg();  
	  }  
	}  



2)Annonymous inner class
A class that have no name is known as annomymous inner class.
Annonymous class can be created by:
1.	Class (may be abstract class also).
2.	Interface
Program of annonymous inner class by abstract class

	abstract class Person{  
	  abstract void eat();  
	}  
	  
	class TestAnnonymousInner{  
	 public static void main(String args[]){  
	  Person p=new Person(){  
	  void eat(){System.out.println("nice fruits");
                               }  
	                       };  	  
	                      p.eat();  
	                      }  
	                    }

What happens behind this code?

	  Person p=new Person(){  
	  void eat(){
                     System.out.println("nice fruits");
                     }  
	  };  
	  
	
1.	A class is created but its name is decided by the compiler which extends the Person class and provides the implementation of the eat() method.
2.	An object of Annonymous class is created that is reffered by p reference variable of Person type. As you know well that Parent class reference variable can refer the object of Child class.
Program of annonymous inner class by interface
	
            interface Eatable{  
	       void eat();  
	            }	  
	          class TestAnnonymousInner1{  
	           public static void main(String args[]){	   
	           Eatable e=new Eatable(){  
	            public void eat(){System.out.println("nice fruits");}  
	                    };  
	                     e.eat();  
	                   }  
	              }  



What does the compiler for annonymous inner class created by interface
It performs two main tasks behind this code:

	  Eatable p=new Eatable(){  
	  void eat(){System.out.println("nice fruits");}  
	  };   
	  

1.	A class is created but its name is decided by the compiler which implements the Eatable interface and provides the implementation of the eat() method.
2.	An object of Annonymous class is created that is reffered by p reference variable of Eatable type. As you know well that Parent class reference variable can refer the object of Child class.
3)Local inner class
A class that is created inside a method is known as local inner class. If you want to invoke the methods of local inner class, you must instantiate this class inside the method.
Program of local inner class


	
         class LocalInner1{  
	       private int data=30;//instance variable  
	       void display(){  
	               class Local{  
	                            void msg(){System.out.println(data);}  
	                            }  
	                            Local l = new Local();  
	                            l.msg();  
	                           }  
	               public static void main(String args[]){  
	                        localInner1 obj=new localInner1();  
	                        obj.display();  
	                      }  
	                   }  


Rule: Local variable can't be private, public or protected.
Rules for Local Inner class
1) Local inner class cannot be invoked from outside the method.
2) Local inner class cannot access non-final local variable.
Program of accessing non-final local variable in local inner class


	class localInner2{  
	 private int data=30;//instance variable  
	 void display(){  
	  int value=50;//local variable must be final  
	  class Local{  
	   void msg(){System.out.println(value);}//C.T.Error  
	  }  
	  Local l=new Local();  
	  l.msg();  
	 }  
	 public static void main(String args[]){  
	  localInner2 obj=new localInner2();  
	  obj.display();  
	 }  
	}  


Program of accessing final local variable in local inner class


	class localInner3{  
	 private int data=30;//instance variable  
	 void display(){  
	  final int value=50;//local variable must be final  
	  class Local{  
	   void msg(){System.out.println(data+" "+value);}//ok  
	  }  
	  Local l=new Local();  
	  l.msg();  
	 }  
	 public static void main(String args[]){  
	  localInner3 obj=new localInner3();  
	  obj.display();  
	 }  
	}  


4)static nested class
A static class that is created inside a class is known as static nested class. It cannot access the non-static members.
•	It can access static data members of outer class including private.
•	static nested class cannot access non-static (instance) data member or method.
Program of static nested class that have instance method

	class TestOuter1{  
	  static int data=30;  
	  
	  static class Inner{  
	   void msg(){System.out.println("data is "+data);}  
	  }  
	   
	  public static void main(String args[]){  
	  TestOuter1.Inner obj=new TestOuter1.Inner();  
	  obj.msg();  
	  }  
	}  


In this example, you need to create the instance of static nested class because it has instance method msg(). But you don't need to create the object of Outer class because nested class is static and static properties, methods or classes can be accessed without object.

Program of static nested class that have static method


	class TestOuter2{  
	  static int data=30;  
	  
	  static class Inner{  
	   static void msg(){System.out.println("data is "+data);}  
	  }  
	   
	  public static void main(String args[]){  
	  TestOuter2.Inner.msg();//no need to create the instance of static nested class  
	  }  
	}  


