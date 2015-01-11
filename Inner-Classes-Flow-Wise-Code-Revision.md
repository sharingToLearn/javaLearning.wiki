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


####################### Olive.java ############################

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

