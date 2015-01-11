Java Inner Class:

It is a class inside another class. To force a data model to follow a hierarchical relationship  

Member Class:

In java we can hide data using private fields. But we can also create member classes which can by ultimate source of encapsulation as it is only visible to the class it is contained in.

Look at the following base classes. We will modify it going further.

############# JarOfOlives.java ################  


           package com.shahbaz.learning.innerclass.memberclasses;
           import java.util.ArrayList;
           public class JarOfOlives {

	         public ArrayList<Olive> jarOfOlives;

	               /*
	                 * Initializer block. Created on object construction only. Basically it is
	                 * called by the constructor after the super() has been called (Either
	                 * explicitly or implicitly). Has access to all member variables unlike
	                 * static blocks
	                  */
	                   {
		                System.out.println("Initializing . . . ");
		                jarOfOlives = new ArrayList<Olive>();
		                jarOfOlives.add(new Olive("American", "Golder"));
	                    }
	           public JarOfOlives(int numberOfOlives, String oliveName, String oliveColor) {
		       for (int i = 0; i < numberOfOlives; i++) {
			jarOfOlives.add(new Olive(oliveName, oliveColor));
		                  }
	                    }
                       }



############ Olive.java ##############



             package com.shahbaz.learning.innerclass.memberclasses;
              public class Olive {
	                      private String oliveName;
	                      private String oliveColor;

	                      public Olive(String oliveName, String oliveColor) {
		                                   this.oliveColor = oliveColor;
		                                   this.oliveName = oliveName;
	                                         }
	                      public String getOliveName() {
		                          return oliveName;
	                                  }

	                      public void setOliveName(String oliveName) {
		                          this.oliveName = oliveName;
	                                  }
	                      public String getOliveColor() {
		                           return oliveColor;
	                                  }
	                      public void setOliveColor(String oliveColor) {
		                            this.oliveColor = oliveColor;
	                                  }
	                      @Override
	                      public String toString() {
		              return "Olive [oliveName=" + oliveName + ", oliveColor=" + oliveColor+ "]";
	                                   }
                                  }



############### Demo.java ##################



                   package com.shahbaz.learning.innerclass.memberclasses;
                   public class MemberClass {
	                    public static void main(String[] args) {
		                 JarOfOlives jarOfOlives = new JarOfOlives(3, "European", "Green");

		                  for (Olive olive : jarOfOlives.jarOfOlives) {
			                    System.out.println(olive);
		                                    }
	                                     }
                                       }



Notice that entire application can view the implementation of Olive class and use it. We will now change it such that only JarOfOlives class can use it. Any other part of application will have to go through the JarOfOlives to use the Olive Class.

To do this we will make Olive Class as member of class JarOfOlives

############# JarOfOlives.java ################


               
               package com.shahbaz.learning.innerclass.memberclasses;
               import java.util.ArrayList;
               public class JarOfOlives {
	                    public ArrayList<Olive> jarOfOlives;

	                            /*
	                             * Initializer block. Created on object construction only. Basically it is
	                             * called by the constructor after the super() has been called (Either
	                             * explicitly or implicitly). Has access to all member variables unlike
	                             * static blocks
	                             */
	                               {
		                          System.out.println("Initializing . . . ");
		                          jarOfOlives = new ArrayList<Olive>();
		                          jarOfOlives.add(new Olive("American", "Golden"));
	                               }

	                               public void addOlives(String oliveName, String oliveColor) {
		                                 jarOfOlives.add(new Olive(oliveName, oliveColor));
	                                        }

	                               public void displayOlives() {
		                              for (Olive olive : jarOfOlives) {
			                      System.out.println(olive.oliveName + " --- " +olive.oliveColor);
		                                             }
	                                         }
	                          /**
	                           * The Olive member class iS unknown to the outer world now. Totally
	                           * encapsulated and can be used by JarOfOlives only.
	                           * 
	                           *	
	                           */
	                            class Olive {
		                                 private String oliveName;
		                                 private String oliveColor;

		                                 public Olive(String oliveName, String oliveColor) {
			                                        this.oliveColor = oliveColor;
			                                        this.oliveName = oliveName;
		                                                }

		                                 public String getOliveName() {
			                                        return oliveName;
		                                                }

		                                 public void setOliveName(String oliveName) {
			                                        this.oliveName = oliveName;
		                                                }

		                                 public String getOliveColor() {
			                                          return oliveColor;
		                                                }

		                                 public void setOliveColor(String oliveColor) {
			                                            this.oliveColor = oliveColor;
		                                                 }
		                                 @Override
		                                 public String toString() {
			                              return "Olive [oliveName=" + oliveName + ", oliveColor="
					                       + oliveColor + "]";
		                                                 }
	                                      }



