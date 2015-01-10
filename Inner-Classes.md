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
1.	class TestMemberOuter1{  
2.	 private int data=30;  
3.	 class Inner{  
4.	  void msg(){System.out.println("data is "+data);}  
5.	 }  
6.	   
7.	 void display(){  
8.	  Inner in=new Inner();  
9.	  in.msg();  
10.	 }  
11.	 public static void main(String args[]){  
12.	  TestMemberOuter1 obj=new TestMemberOuter1();  
13.	  obj.display();  
14.	 }  
15.	}  
Example of member inner class that is invoked outside a class
In this example, we are invoking the msg() method of Inner class from outside the outer class i.e. Test class. 
1.	<b><i>//Program of member inner class that is invoked outside a class</i></b>  
2.	  
3.	class Outer{  
4.	  private int data=30;  
5.	  class Inner{  
6.	   void msg(){System.out.println("data is"+data);}  
7.	  }  
8.	}  
9.	  
10.	class TestMemberInner{  
11.	 public static void main(String args[]){  
12.	  Outer obj=new Outer();  
13.	  Outer.Inner in=obj.new Inner();  
14.	  in.msg();  
15.	  }  
16.	}  

2)Annonymous inner class
A class that have no name is known as annomymous inner class.
Annonymous class can be created by:
1.	Class (may be abstract class also).
2.	Interface
Program of annonymous inner class by abstract class
1.	abstract class Person{  
2.	  abstract void eat();  
3.	}  
4.	  
5.	class TestAnnonymousInner{  
6.	 public static void main(String args[]){  
7.	  Person p=new Person(){  
8.	  void eat(){System.out.println("nice fruits");}  
9.	  };  
10.	  
11.	  p.eat();  
12.	 }  
13.	}

What happens behind this code?
1.	  Person p=new Person(){  
2.	  void eat(){System.out.println("nice fruits");}  
3.	  };  
4.	  
5.	 }  
6.	}  
1.	A class is created but its name is decided by the compiler which extends the Person class and provides the implementation of the eat() method.
2.	An object of Annonymous class is created that is reffered by p reference variable of Person type. As you know well that Parent class reference variable can refer the object of Child class.
Program of annonymous inner class by interface
1.	interface Eatable{  
2.	 void eat();  
3.	}  
4.	  
5.	class TestAnnonymousInner1{  
6.	 public static void main(String args[]){  
7.	   
8.	 Eatable e=new Eatable(){  
9.	  public void eat(){System.out.println("nice fruits");}  
10.	 };  
11.	 e.eat();  
12.	 }  
13.	}  
What does the compiler for annonymous inner class created by interface
It performs two main tasks behind this code:
1.	  Eatable p=new Eatable(){  
2.	  void eat(){System.out.println("nice fruits");}  
3.	  };  
4.	  
5.	 }  
6.	}  
1.	A class is created but its name is decided by the compiler which implements the Eatable interface and provides the implementation of the eat() method.
2.	An object of Annonymous class is created that is reffered by p reference variable of Eatable type. As you know well that Parent class reference variable can refer the object of Child class.
3)Local inner class
A class that is created inside a method is known as local inner class. If you want to invoke the methods of local inner class, you must instantiate this class inside the method.
Program of local inner class
1.	public class localInner1{  
2.	 private int data=30;//instance variable  
3.	 void display(){  
4.	  class Local{  
5.	   void msg(){System.out.println(data);}  
6.	  }  
7.	  Local l=new Local();  
8.	  l.msg();  
9.	 }  
10.	 public static void main(String args[]){  
11.	  localInner1 obj=new localInner1();  
12.	  obj.display();  
13.	 }  
14.	}  
Rule: Local variable can't be private, public or protected.
________________________________________
Rules for Local Inner class
1) Local inner class cannot be invoked from outside the method.
2) Local inner class cannot access non-final local variable.
Program of accessing non-final local variable in local inner class
1.	class localInner2{  
2.	 private int data=30;//instance variable  
3.	 void display(){  
4.	  int value=50;//local variable must be final  
5.	  class Local{  
6.	   void msg(){System.out.println(value);}//C.T.Error  
7.	  }  
8.	  Local l=new Local();  
9.	  l.msg();  
10.	 }  
11.	 public static void main(String args[]){  
12.	  localInner2 obj=new localInner2();  
13.	  obj.display();  
14.	 }  
15.	}  
Program of accessing final local variable in local inner class
1.	class localInner3{  
2.	 private int data=30;//instance variable  
3.	 void display(){  
4.	  final int value=50;//local variable must be final  
5.	  class Local{  
6.	   void msg(){System.out.println(data+" "+value);}//ok  
7.	  }  
8.	  Local l=new Local();  
9.	  l.msg();  
10.	 }  
11.	 public static void main(String args[]){  
12.	  localInner3 obj=new localInner3();  
13.	  obj.display();  
14.	 }  
15.	}  
4)static nested class
A static class that is created inside a class is known as static nested class. It cannot access the non-static members.
•	It can access static data members of outer class including private.
•	static nested class cannot access non-static (instance) data member or method.
Program of static nested class that have instance method
1.	class TestOuter1{  
2.	  static int data=30;  
3.	  
4.	  static class Inner{  
5.	   void msg(){System.out.println("data is "+data);}  
6.	  }  
7.	   
8.	  public static void main(String args[]){  
9.	  TestOuter1.Inner obj=new TestOuter1.Inner();  
10.	  obj.msg();  
11.	  }  
12.	}  
In this example, you need to create the instance of static nested class because it has instance method msg(). But you don't need to create the object of Outer class because nested class is static and static properties, methods or classes can be accessed without object.

Program of static nested class that have static method
1.	class TestOuter2{  
2.	  static int data=30;  
3.	  
4.	  static class Inner{  
5.	   static void msg(){System.out.println("data is "+data);}  
6.	  }  
7.	   
8.	  public static void main(String args[]){  
9.	  TestOuter2.Inner.msg();//no need to create the instance of static nested class  
10.	  }  
11.	}  


